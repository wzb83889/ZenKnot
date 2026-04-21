# 🧘 ZenKnot

> 多租户智能体驾驭平台 · 易学禅意 · 知识图谱织机

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Vue](https://img.shields.io/badge/Vue-3.5+-42b883?logo=vue.js)](https://vuejs.org/)
[![LangChain](https://img.shields.io/badge/LangChain-0.3+-1C3C3C?logo=langchain)](https://www.langchain.com/)
[![Neo4j](https://img.shields.io/badge/Neo4j-5.x-008CC1?logo=neo4j)](https://neo4j.com/)
[![DeepAgents](https://img.shields.io/badge/DeepAgents-supported-2E7D64)](https://github.com/langchain-ai/deepagents)

---

## 📖 简介

**ZenKnot**  —— 一只结，可系万千租户；一念觉，可解纷繁图谱。

平台将 **LightRAG** 知识库与 **Neo4j** 知识图谱深度融合，基于 **LangChain + Vue + FastAPI** 构建，支持多租户隔离、DeepAgents 深度智能体、MinerU PDF 解析及 MCP 协议扩展。每个租户拥有独立的“禅园”，智能体在此检索、推理、生成，如行云流水。

## ✨ 核心特性

- 🧘 **多租户禅境**：租户级数据隔离，独立知识图谱命名空间与 Agent 沙箱
- 📚 **LightRAG 智藏**：向量 + 图谱混合检索，语义与结构双重召回
- 🕸️ **Neo4j 法脉**：知识图谱存储与推理，关系即缘起，路径即开示
- 🤖 **DeepAgents 行脚**：基于 LangChain 的深度智能体，自主规划工具调用链
- 📄 **MinerU 解经**：PDF/文档智能解析，将经卷化为可读之法
- 🔌 **MCP 云水**：标准 MCP 协议支持，随时扩展外部工具与数据源
- 🌿 **Vue 明心界面**：简洁禅意 UI，租户视图、图谱可视化、对话日志
- ⚡ **FastAPI 应供**：高性能异步 API，自动生成 OpenAPI 文档

## 🧱 技术栈

| 领域       | 技术选型                              |
|-----------|---------------------------------------|
| 后端框架   | FastAPI + Uvicorn                     |
| AI 编排    | LangChain + DeepAgents                |
| 知识图谱   | Neo4j + LightRAG                      |
| 文档解析   | MinerU                                |
| 协议扩展   | MCP (Model Context Protocol)          |
| 前端框架   | Vue 3 + Vite + Pinia                  |
| 数据库     | Neo4j (主) + 向量库（可选 PGVector）   |
| 部署       | Docker Compose / Kubernetes           |

## 🚀 快速开始

### 前置要求
- Python 3.10+
- Node.js 18+
- Neo4j 5.x（或使用 Docker 启动）
- （可选）Docker Compose

### 克隆仓库
```bash
git clone https://github.com/your-org/ZenKnot.git
cd ZenKnot
