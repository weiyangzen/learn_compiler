# Research: sources/bcc/examples/networking/vlan_learning/vlan_learning.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/vlan_learning/vlan_learning.c`
- Purpose: tc example that learns reverse VLAN/interface mappings dynamically and forwards between a physical VLAN trunk and virtual endpoints.
- Key symbols/config: `ingress` maps source MAC to output ifindex/config, `egress` maps source ifindex to learned reverse path and VLAN tags; `handle_phys2virt()` pops VLAN and redirects inward, `handle_virt2phys()` pushes saved VLAN tags and redirects outward.
- Integration/risk/study notes: clever demonstration of BPF-assisted L2/VLAN learning; reverse learning is keyed only by ifindex, so multi-tenant ambiguity would appear if interfaces are reused more broadly.
