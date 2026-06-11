# Research: sources/bpf-next/arch/mips/include/asm/asm-eva.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/asm-eva.h`
Purpose: macro layer abstracting normal vs EVA load/store/cache instruction encodings for both C inline-asm strings and assembler sources. Key symbols: `kernel_*` and `user_*` instruction macros, `__BUILD_EVA_INSN`. Dependencies/integration: included by `asm.h` and used by low-level copy/uaccess code. Risks/study: on 32-bit builds `ld/sd` macros intentionally collapse to word operations because true 64-bit ops are unavailable.
