# Research: sources/bcc/examples/networking/neighbor_sharing/tc_neighbor_sharing.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/neighbor_sharing/tc_neighbor_sharing.py`
- Purpose: builds a namespace simulation with “neighbors”, “locals”, and a WAN interface to demonstrate tc-based rate limiting based on learned IP membership.
- Key symbols/config: loads three tc functions (`classify_wan`, `pass`, `classify_neighbor`), attaches two ingress filters with different priorities/rates to WAN, and spawns `netserver` in namespaces.
- Integration/risk/study notes: integration role is mostly orchestration of the BPF classifier into qdisc policy; behavior depends on pyroute2 tc syntax and privileged setup.
