# Research: sources/bpf-next/arch/nios2/include/asm/linkage.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/linkage.h`
Purpose: assembler alignment definitions required by generic Linux linkage macros. Exposes `__ALIGN` and `__ALIGN_STR` as `.align 4`; integration is purely build/assembly support. Study note: changing this affects function/data alignment across handwritten assembly.
