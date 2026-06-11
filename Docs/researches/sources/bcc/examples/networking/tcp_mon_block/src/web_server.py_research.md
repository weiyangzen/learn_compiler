# Research: sources/bcc/examples/networking/tcp_mon_block/src/web_server.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tcp_mon_block/src/web_server.py`
- Purpose: intentionally vulnerable Flask server used to demonstrate blocking outbound SSRF requests.
- Key symbols/config: `/public_ip` endpoint reads `api` query parameter and proxies it with `requests.get()`, with IPv6 disabled in urllib3.
- Integration/risk/study notes: integration target for `tcp_mon_block`; security flaw is intentional and central to the example.
