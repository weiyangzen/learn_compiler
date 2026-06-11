# Research: sources/bpf-next/arch/s390/lib/mem.S

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/mem.S`
- Purpose: hand-written assembly implementations of `memmove`, `memset`, `memcpy`, and fixed-width memset helpers.
- Important symbols: exported `__memmove`/`memmove`, `__memset`/`memset`, `__memcpy`/`memcpy`, and `__memset16/32/64`. Uses `mvc`, `xc`, `stc`, and generated branch thunks.
- Dependencies: s390 assembly/linkage macros and nospec branch thunk support.
- Integration role: performance-critical libc-like primitives used throughout the kernel.
- Risks: overlap handling in `memmove` is manual and reverse-copy path is byte-by-byte. The implementation relies on `exrl` against tiny template instructions for remainders, which is compact but opaque.
- Study notes: the file distinguishes zero-fill from nonzero fill in `memset` because `xc` is preferred for clears; that is the main architecture-specific optimization choice.
