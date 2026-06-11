# Research: sources/bpf-next/tools/include/uapi/linux/const.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/const.h`
Purpose: provides constant-construction and alignment macros that work in both C and assembly contexts. Important symbols are `_AC`, `_AT`, `_UL`, `_ULL`, `_BITUL`, `_BITULL`, `_BIT128`, `__ALIGN_KERNEL`, and `__KERNEL_DIV_ROUND_UP`; behavior depends on `__ASSEMBLY__`. Integration role: this is low-level plumbing used by other UAPI headers needing typed constants and portable alignment helpers. Risks/study notes: `_BIT128` is intentionally unavailable to asm, and these macros rely on type context, so silent truncation or unexpected type promotion is the main hazard.
