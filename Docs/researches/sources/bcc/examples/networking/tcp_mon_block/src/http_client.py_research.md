# Research: sources/bcc/examples/networking/tcp_mon_block/src/http_client.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tcp_mon_block/src/http_client.py`
- Purpose: simple test client that exercises allowed and blocked SSRF-style outbound requests through the monitored web server.
- Key symbols/config: first request uses allowed `https://api.ipify.org`, second uses a disallowed MAC-vendor API URL.
- Integration/risk/study notes: depends on the paired Flask server and the policy loader; behavior is demonstrative rather than robust.
