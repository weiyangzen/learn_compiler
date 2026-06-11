# Research: sources/bpf-next/arch/alpha/include/asm/sfp-machine.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/sfp-machine.h`
Purpose: Alpha backend configuration for software floating-point emulation. Key symbols: `_FP_*` word-size/meat macros, NaN preference logic, rounding-mode constants from FPCR, exception-flag mapping. Depends on glibc-style soft-fp framework and Alpha FPCR/SWCR definitions. Role: tells generic soft-fp code how Alpha wants operations, NaNs, and exceptions handled. Risks/study: NaN choice explicitly prefers operand `Fb` then `Fa`, matching the cited architecture behavior.
