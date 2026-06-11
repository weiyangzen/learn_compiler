# Research: sources/bpf-next/net/nsh/nsh.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nsh/nsh.c`
Purpose: core NSH push/pop helpers plus GSO segmentation support for NSH-encapsulated packets. Important symbols: exported `nsh_push()` and `nsh_pop()`, `nsh_gso_segment()`, and packet offload registration via `nsh_packet_offload`. Dependencies/integration: uses `struct nshhdr` helpers from `net/nsh.h`, tunnel protocol conversion helpers from `net/tun_proto.h`, and registers an `ETH_P_NSH` offload path used by other subsystems such as Open vSwitch actions. Risks/study notes: header rewrite logic depends on whether the skb still has a MAC header (`skb->mac_len`); GSO path temporarily strips NSH, segments inner payload, then reconstructs outer framing, so header offset handling is a key correctness area.
