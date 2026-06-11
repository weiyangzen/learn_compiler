# Research: sources/bpf-next/drivers/s390/net/qeth_l3.h

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_l3.h`
- Purpose: declares layer-3 address/IP takeover abstractions and the exported L3 helper surface.
- Important symbols/configuration: `enum qeth_ip_types`, `struct qeth_ipaddr`, `struct qeth_ipato_entry`, inline init/match/hash helpers, and exported sysfs group pointer `qeth_l3_attr_groups[]`.
- Dependencies: uses `qeth_core.h` plus Linux IPv6 hashing/comparison helpers and `linux/hashtable.h`.
- Integration role: provides the common address model used by L3 runtime code and sysfs configuration code.
- Risks: `qeth_l3_addr_match_all()` intentionally assumes the caller already matched by protocol/address; misuse would make equality checks incomplete.
- Study notes: NORMAL/VIPA/RXIP are handled uniformly in one address structure, with `ref_counter`, `disp_flag`, and `ipato` driving lifecycle and takeover semantics.
