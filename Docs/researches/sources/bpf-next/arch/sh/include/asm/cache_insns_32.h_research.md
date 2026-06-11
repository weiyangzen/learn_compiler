# Research: sources/bpf-next/arch/sh/include/asm/cache_insns_32.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/cache_insns_32.h`
Purpose: inline cache maintenance instruction wrappers and register-alignment helper. Key symbols: `__icbi`, `__ocbp`, `__ocbi`, `__ocbwb`, `register_align()`. Dependencies/integration: `__icbi` degrades to `mb()` off SH4A. Study note: many barrier/cache macros elsewhere rely on these definitions.
