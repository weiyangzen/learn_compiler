# Research: sources/bpf-next/arch/sh/include/asm/atomic-llsc.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/atomic-llsc.h`
Purpose: SH-4A atomic ops using `movli.l`/`movco.l` loops. Key symbols: macro-generated `arch_atomic_*` operations with `synco` on return/fetch variants. Dependencies/integration: chosen for `CONFIG_CPU_SH4A`. Study note: comments point out return-value variants are essentially free on this ISA because result lives in the required register already.
