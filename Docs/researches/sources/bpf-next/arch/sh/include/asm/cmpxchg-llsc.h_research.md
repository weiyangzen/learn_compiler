# Research: sources/bpf-next/arch/sh/include/asm/cmpxchg-llsc.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-llsc.h`
Purpose: SH-4A `xchg`/`cmpxchg` using `movli.l`/`movco.l`. Key symbols: `xchg_u32()`, `__cmpxchg_u32()`, plus included small-width emulation. Integration role: preferred backend on SH4A. Study note: both operations end with `synco`.
