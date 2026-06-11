# Research: sources/bpf-next/include/net/stp.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/stp.h`
Purpose: minimal registration interface for STP-like L2 control protocol handlers keyed by multicast MAC. Important symbols: `struct stp_proto`, `stp_proto_register()`, `stp_proto_unregister()`. Dependencies/integration: callback receives `sk_buff` and `net_device`; this is a small glue layer between Ethernet receive paths and protocol-specific bridge/STP consumers. Risks/study notes: the header is intentionally tiny; most behavior lives in registrants, so research should follow who registers `stp_proto` instances and how `group_address` matching is performed.
