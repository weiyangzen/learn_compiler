# Research: sources/bcc/examples/networking/vlan_filter/data-plane-tracing.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/vlan_filter/data-plane-tracing.c`
- Purpose: socket filter that keeps only UDP packets destined to port 4789, i.e. VXLAN data-plane traffic.
- Key symbols/config: Ethernet -> IPv4 -> UDP parser using `bcc/proto.h`; returns `-1` on VXLAN UDP packets and `0` otherwise.
- Integration/risk/study notes: the name mentions VLAN tracing, but the kernel filter itself only isolates VXLAN traffic; richer decoding happens in Python.
