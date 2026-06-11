# Research: sources/bcc/examples/networking/distributed_bridge/main.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/distributed_bridge/main.py`
- Purpose: builds a multi-namespace VXLAN/GRETAP bridge simulation and launches per-host tunnel agents.
- Key symbols/config: global flags `multicast`, `dhcp`, `gretap` are derived from argv keywords; `TunnelSimulation.start()` creates namespaces, starts `tunnel.py` or `tunnel_mesh.py`, and validates connectivity with ping.
- Integration/risk/study notes: depends on `pyroute2`, local helper `simulation.py`, and privileged namespace/network operations; exception handling is broad, and lifecycle cleanup relies on best-effort process termination.
