# Research: sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_nbyte.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_nbyte.h`
Purpose: tc ematch raw-byte matcher ABI. Important symbols: `struct tcf_em_nbyte` with offset, bitfield length, and layer selector; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: simple serialized instruction for fixed-length byte comparisons. Risks/study: bitfield packing and layer-relative offsets are the main correctness points.
