# Research: sources/bpf-next/arch/powerpc/boot/div64.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/div64.S`
Purpose: assembly helpers for 64/32 division and 64-bit shifts on 32-bit PowerPC boot code. Key symbols: `__div64_32`, `__ashrdi3`, `__ashldi3`, `__lshrdi3`. Dependencies: `ppc_asm.h`, compiler runtime expectations. Role: supplies arithmetic primitives used by formatting and other C code when libgcc is unavailable. Risks/study: `__div64_32` assumes the high 32 bits of the dividend are initially non-zero; behavior is ABI-critical.
