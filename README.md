<div align="center">

# Underport

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ladder-dark.svg">
  <img src="assets/ladder-light.svg" alt="SIP call flow across Kamailio, RTPEngine and Asterisk" width="530">
</picture>

</div>

---

Voice over IP engineer building AI-powered communication products. This profile collects my professional MVPs and proofs of concept, public and private.

### What I build

**Real-time voice platforms.** SIP routing and media with Kamailio, Asterisk, FreeSWITCH, OpenSIPS and RTPEngine. I analyze traffic with sngrep and tcpdump and design for high availability.

**AI services around the call.** Python backends (FastAPI) that connect LLMs, RAG and voice pipelines to live communications.

**Fast MVPs.** Containerized from day one with Docker, so a proof of concept can move to production without a rewrite.

### Selected projects

| Project | What it is | Stack |
|---|---|---|
| [doDNS-ip-refresh](https://github.com/underport/doDNS-ip-refresh) | A container that keeps DigitalOcean DNS records pointing at the machine's current public IP | Docker Compose, Shell |
| [docker-fail2ban](https://github.com/underport/docker-fail2ban) | Fail2ban in a container, forked from crazy-max with my own configuration | Docker, fail2ban |
| asterisk-v22.x-alpine-base | Asterisk 22 base image on Alpine | Asterisk, Docker |
| kamailio-v5.8-alpine-base | Kamailio 5.8 base image on Alpine | Kamailio, Docker |
| rtpengine tuning + ha | Tuned RTPEngine configuration with a keepalive for high availability between media nodes | RTPEngine |
| open-voice-metrics | Real-time RTP observability correlated by Call-ID, with CDR history and a HOMER-style SIP call flow | RTPEngine, HEP, Redis, PostgreSQL, Next.js |
| tenderfy-ai | Tender management: finds notices on TED and PLACSP, analyzes each tender with cited RAG and prepares the bid. Works with any LLM, paid or local | FastAPI, React, PostgreSQL, ChromaDB, LiteLLM |
| Open MuseTalk Studio + LiveKit | Web studio for talking avatars with MuseTalk and real-time streaming through LiveKit | MuseTalk, LiveKit, Next.js |

---

## Tech stack

<p align="left">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
<img src="https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white" />
</p>

**Voice:** Kamailio, Asterisk, FreeSWITCH, OpenSIPS, RTPEngine, coturn, LiveKit, SIP, RTP, WebRTC, HEP.
**AI:** LiteLLM, RAG, ChromaDB, pgvector, Pipecat, MCP, MuseTalk.


> In the binary world, I choose to be the one who decodes the noise.
