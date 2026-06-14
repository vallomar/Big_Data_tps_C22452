# Big Data Processing: HDFS & Apache Spark Cluster

This repository contains the environment configuration and practical assignments (TP) for setting up a distributed big data processing pipeline. It utilizes **Hadoop HDFS** for distributed storage and **Apache Spark** (via **PySpark**) for distributed processing, all running in a multi-container Docker cluster.

---

## 📂 Project Structure

```bash
├── docker-compose.yml        # Setup 1: PySpark Jupyter (Old image) + Spark & HDFS Cluster
├── docker-compose 2.yml      # Setup 2: PySpark Jupyter (Spark 3.5.0) + Spark & HDFS Cluster
├── data/
│   └── yellow_tripdata_2021-01.csv # Input dataset (NYC Taxi Trips, 120+ MB)
├── tp1_hdfs.ipynb            # Practical Assignment 1: HDFS File Ops & Block Inspection
├── tp2_spark.ipynb           # Practical Assignment 2: PySpark Data Engineering & Analysis
├── .gitignore                # Git ignore configuration for datasets and checkpoints
└── README.md                 # Project documentation
```

---

## 🏗️ Cluster Architecture & Services

The cluster is composed of 6 microservices orchestrated via Docker Compose:

1. **Storage Layer (HDFS)**:
   - **`namenode`**: Coordinates file metadata, namespace, and tracks data block distributions.
   - **`datanode`**: Stores the actual blocks of files and handles read/write requests.
2. **Compute Layer (Spark)**:
   - **`bd-spark-master`**: Coordinates Spark cluster resources and distributes jobs.
   - **`bd-spark-worker-1`** & **`bd-spark-worker-2`**: Execute Spark tasks in parallel.
   - **`bd-spark-history-server`**: Logs and displays completed Spark application details.
3. **Development Interface**:
   - **`bd-pyspark-jupyter`**: A Jupyter Lab instance containing PySpark libraries, allowing interactive python development on the cluster.

### Port & Web UI Mappings

| Service | Web UI / Port | Port on Host | Description |
| :--- | :--- | :--- | :--- |
| **Jupyter Lab** | `/` | `8888` | Development Environment |
| **HDFS NameNode** | `http://localhost:9870` | `9870` | HDFS Filesystem Browser & Health |
| **Spark Master** | `http://localhost:8080` (or `8088`)* | `8080` / `8088` | Spark Cluster Resource Manager |
| **Spark History** | `http://localhost:18081` | `18081` | Completed Spark Jobs Logs |

*\*Note: `docker-compose 2.yml` maps Spark Master to port `8088` to avoid common host system conflicts.*

---

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose installed.
- Minimum 8GB memory allocated to Docker (recommended 10-12GB due to Hadoop + Spark resource requirements).

### 1. Launch the Cluster
Navigate to the project directory and start the Docker containers in the background:
```bash
docker-compose up -d
```
To verify all services are running correctly:
```bash
docker ps
```

### 2. Access Jupyter Lab
Open your browser and go to `http://localhost:8888`. You will see the workspace containing `tp1_hdfs.ipynb` and `tp2_spark.ipynb`.

### 3. Shutting Down the Cluster
To stop all services and free up system resources:
```bash
docker-compose down
```

---

## 📝 TP Assignments Overview

### 📓 TP 1: Hadoop Distributed File System (HDFS)
This notebook focus on the HDFS command-line interface (`hdfs dfs`) and physical file distribution details.

* **Cluster Report**: Run administrative summaries using `hdfs dfsadmin -report`.
* **Distributed Operations**:
  - `mkdir`: Creating directory hierarchies inside HDFS (`/data/yellow_taxi`).
  - `put`: Uploading the large CSV taxi dataset (`data/yellow_tripdata_2021-01.csv`) from the local container workspace to HDFS.
  - `ls`: Recursive listing of folders.
  - `cat` / `tail`: Reading file streams directly from HDFS blocks.
* **Block Storage Auditing (`fsck`)**: Running `hdfs fsck <path> -files -blocks -locations` to inspect how HDFS partitions the taxi trip file into physical blocks, which block IDs are generated, and how replicas are placed across the DataNodes.

---

### 📓 TP 2: PySpark Ingestion & Visualizations
This notebook handles processing and querying large datasets using Apache Spark DataFrames and Spark SQL.

* **Connection Configuration**: Connects to the standalone Spark master `spark://bd-spark-master:7077`.
* **Dataset Ingestion**: Reads the dataset with schema inference. Features fallback loading logic (attempts HDFS first, falls back to local workspace `/home/jovyan/work/data/...` if HDFS has not been populated).
* **Data Cleaning**: Discards anomalies (records with zero/negative distances, zero passenger count, or invalid fare prices) to prepare a clean dataframe.
* **Aggregations**:
  - Trips, average distance, and average fare metrics grouped by **Vendor**.
  - Tipping ratios (tip percentage vs fare amount) compared across **Payment Methods** (Credit Card vs Cash).
  - Hourly taxi ride demand trends.
* **Spark SQL Queries**: Creates temporary database views (`taxi_trips`) and executes standard SQL queries.
* **Interactive Visualizations**: Converts small aggregated query dataframes into Pandas to plot charts (Line chart for hourly trip peaks, Bar chart for tip averages, and a sampled Scatter plot of trip distance vs cost).
* **Columnar Export**: Saves the final refined dataframe into the efficient, parquet format inside `/data/cleaned_yellow_tripdata.parquet`.
