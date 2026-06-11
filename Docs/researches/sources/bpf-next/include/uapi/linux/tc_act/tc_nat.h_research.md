# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_nat.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_nat.h`
Purpose: tc stateless IPv4 NAT action ABI. Important symbols: `TCA_NAT_*` attrs, `TCA_NAT_FLAG_EGRESS`, and `struct tc_nat` containing old/new/mask addresses and flags; depends on `<linux/pkt_cls.h>` and `<linux/types.h>`. Integration role: userspace configures per-packet address translation in tc. Risks/study: fields are explicitly `__be32`, so endian correctness matters; this header exposes only IPv4 address rewriting.
