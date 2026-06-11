# Research: sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_meta.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_meta.h`
Purpose: tc ematch metadata comparison ABI. Important symbols: `TCA_EM_META_*` attrs, `tcf_meta_val`/`tcf_meta_hdr`, type/id extraction macros, type enums, and long metadata-id enum covering skb/socket properties; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: lets tc match on packet/socket metadata rather than raw bytes. Risks/study: `kind` encodes both type and id, and the enum already contains reserved/unimplemented ids that still shape ABI.
