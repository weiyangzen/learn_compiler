# Research: sources/bpf-next/include/uapi/linux/const.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/const.h`
Purpose: shared constant/bit/alignment helper macros usable from both C and assembly UAPI consumers. Important symbols: `_AC`, `_AT`, `_UL`, `_ULL`, `_BITUL`, `_BITULL`, `_BIT128`, alignment helpers `__ALIGN_KERNEL*`, and division helpers `__KERNEL_DIV_ROUND_*`. Dependencies/integration: foundational macro header reused by other UAPI headers such as `coresight-stm.h` and `devlink.h`. Risks/study notes: behavior changes under `__ASSEMBLY__`; `_BIT128` is deliberately C-only, and the rounding macro uses statement expressions / type deduction, so it is GCC-style C rather than generic preprocessor arithmetic.
