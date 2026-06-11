# Research: sources/bcc/examples/networking/distributed_bridge/tunnel.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/distributed_bridge/tunnel.py`
- Purpose: user-space controller for the multicast VXLAN bridge mode.
- Key symbols/config: loads `tunnel.c`, attaches `handle_ingress` to VXLAN ingress and `handle_egress` to per-tenant dummy interfaces, seeds `conf`, `vni2if`, and broadcast `mac2host` entries, and creates per-VNI bridges with IPs.
- Integration/risk/study notes: depends on `pyroute2`, `netaddr`, and privileged network setup; statistics dump at exit reads `mac2host` as learned control-plane state.
