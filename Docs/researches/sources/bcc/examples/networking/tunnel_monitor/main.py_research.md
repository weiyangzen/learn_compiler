# Research: sources/bcc/examples/networking/tunnel_monitor/main.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tunnel_monitor/main.py`
- Purpose: builds a multi-host VXLAN simulation, launches netservers and one monitor instance, and serves a browser UI directory over HTTP.
- Key symbols/config: `num_hosts = 9`, `num_vnis = 4`; hosts get VXLAN devices and bridges with per-VNI client veths; `serve_http()` serves `chord-transitions` on port 8080.
- Integration/risk/study notes: ties the BPF monitor to a specific visualization directory layout; root/network privileges and local UI checkout are assumed.
