# Research: sources/bcc/examples/networking/tunnel_monitor/monitor.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tunnel_monitor/monitor.c`
- Purpose: tc-based tunnel traffic monitor that records per-VNI/per-endpoint counters for inner and outer IPv4 flows.
- Key symbols/config: `stats` hash keyed by `{inner_sip,inner_dip,outer_sip,outer_dip,vni}`, `parser` prog array for staged parsing, `skb->cb[]` scratch slots to pass outer metadata to inner parser.
- Integration/risk/study notes: good example of tc tail-call style decomposition; only VXLAN over UDP/IPv4 is parsed, multicast/broadcast outer destination MACs are skipped, and `skb->cb` scratch use assumes exclusive control of those slots.
