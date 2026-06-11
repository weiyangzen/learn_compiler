# Research: sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_cmp.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_cmp.h`
Purpose: tc ematch compare-expression ABI. Important symbols: `struct tcf_em_cmp` with bitfields for alignment/flags/layer/operator, alignment enum values, and `TCF_EM_CMP_TRANS`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: serialized match predicate inside tc ematch trees. Risks/study: packed bitfield layout is ABI-visible and layer/operator meanings are external.
