# Research: sources/bpf-next/arch/alpha/include/uapi/asm/compiler.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/compiler.h`
Purpose: user-visible/compiler-visible Alpha builtins and fallback asm wrappers for byte extract/insert, population count, cttz/ctlz, and BWX loads/stores. Key symbols: `__kernel_ins*`, `__kernel_ext*`, `__kernel_cmpbge`, `__kernel_cttz/ctlz/ctpop`, optional `__kernel_ldbu/stw` macros. Depends on GCC version and CPU feature macros like `__alpha_cix__`/`__alpha_bwx__`. Risks/study: semantics vary by compiler/feature availability, but macro names are used throughout low-level arch code.
