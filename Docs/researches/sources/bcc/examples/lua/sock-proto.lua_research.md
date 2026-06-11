# Research: sources/bcc/examples/lua/sock-proto.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/sock-proto.lua`
- Purpose: counts loopback packets per IP protocol.
- Key symbols/config: hash map preseeded for ICMP/TCP/UDP, socket program reads `pkt.ip.proto`, user loop prints counts for protocols 1/6/17.
- Integration/risk/study notes: trivial classifier example; only sees traffic on `lo`.
