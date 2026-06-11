# Research: sources/bpf-next/arch/xtensa/include/asm/asm-prototypes.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/asm-prototypes.h`
Purpose: central asm-visible C prototype collection for Xtensa plus compiler runtime helpers.
Key pieces: includes prototypes from cacheflush/checksum/ftrace/page/string/uaccess and declares soft-division/shift helpers like `__ashrdi3`, `__umodsi3`.
Integration/risk/study: indicates Xtensa kernels may rely on compiler-emitted helper symbols in low-level code.
