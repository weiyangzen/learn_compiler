# Research: sources/bcc/examples/networking/vlan_learning/vlan_learning.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/vlan_learning/vlan_learning.py`
- Purpose: builds a simulated physical trunk plus worker/client namespaces and drives the VLAN-learning datapath.
- Key symbols/config: seeds `ingress` map with worker MAC -> ifindex ownership, attaches `handle_phys2virt` to `eth0b` ingress and `handle_virt2phys` to worker namespaces, then launches curl loops and prints ingress/egress byte counters.
- Integration/risk/study notes: integration role is controller/demo harness; uses randomized VLAN assignment and duplicated client IPs (`172.16.1.100/24`) in separate namespaces.
