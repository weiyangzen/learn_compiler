# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_sample.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_sample.h`
Purpose: tc sampling action ABI. Important symbols: empty `struct tc_sample`, attrs for rate, truncation size, and psample group, with dependencies on `<linux/types.h>`, `<linux/pkt_cls.h>`, and `<linux/if_ether.h>`. Integration role: userspace configures packet sampling/export via netlink. Risks/study: actual sampling behavior comes from attribute values; header is minimal.
