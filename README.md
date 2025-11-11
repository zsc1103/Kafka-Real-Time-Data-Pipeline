# Kafka-Real-Time-Data-Pipeline

**Tech Stack:** Apache Kafka, Spark Structured Streaming, Elasticsearch, Kibana, Python

## Overview
A real-time data pipeline that ingests, processes, and visualizes unstructured text data through event-driven ETL (Extract-Transform-Load).  
It showcases how to integrate Kafka and Spark for low-latency stream processing and NLP entity recognition.

## Architecture
- **Data Ingestion:** Kafka producers publish real-time event streams  
- **Stream Processing:** Spark Structured Streaming consumes Kafka topics  
- **Storage & Search:** Elasticsearch stores processed data  
- **Visualization:** Kibana dashboard for real-time analytics  

## Key Features
- Implemented Named Entity Recognition (NER) pipeline for text enrichment  
- Built scalable ETL using Spark Streaming  
- Created end-to-end event monitoring with Kibana  
- Configured multi-topic Kafka cluster for structured event flows  

## Outcome
Enabled near real-time insight extraction from live data streams with robust scalability.
