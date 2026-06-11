# Research: sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_text.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_text.h`
Purpose: tc ematch text/pattern matcher ABI. Important symbols: `TC_EM_TEXT_ALGOSIZ` and `struct tcf_em_text` holding algorithm name, offset bounds, pattern length, and layer selectors; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace picks a text-search algorithm and byte window for payload matching. Risks/study: algorithm name length is fixed at 16 bytes and bounds/layers drive interpretation.
