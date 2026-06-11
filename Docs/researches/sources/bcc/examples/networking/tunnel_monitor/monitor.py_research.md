# Research: sources/bcc/examples/networking/tunnel_monitor/monitor.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tunnel_monitor/monitor.py`
- Purpose: attaches the monitor tc programs, configures the prog-array jump table, and periodically writes total/delta JSON snapshots for the web UI.
- Key symbols/config: loads four tc funcs (`handle_ingress`, `handle_egress`, `handle_outer`, `handle_inner`), fills `parser[1]` and `parser[2]`, and serializes map entries into `tunnel.json` and `tunnel-delta.json`.
- Integration/risk/study notes: integration role is pure control-plane/exporter; JSON files are atomically rotated via rename, but the infinite loop leaves `ipdb.release()` unreachable.
