# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_ife.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_ife.h`
Purpose: tc IFE encode/decode action ABI. Important symbols: `IFE_ENCODE`/`IFE_DECODE`, `struct tc_ife` with flags, and attrs for DMAC/SMAC/type/metadata list; depends on `<linux/types.h>`, `<linux/pkt_cls.h>`, and `<linux/ife.h>`. Integration role: netlink representation for In-situ Flow Information encapsulation/decapsulation. Risks/study: encode/decode flags are mutually exclusive by comment, and metadata semantics depend on external IFE definitions.
