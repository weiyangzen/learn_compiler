# Research: sources/bpf-next/arch/sh/include/asm/cmpxchg.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/cmpxchg.h`
Purpose: top-level cmpxchg/xchg selector and type-dispatch wrapper for SH. Key symbols: backend includes, `__arch_xchg`, `arch_xchg`, `__cmpxchg()`, `arch_cmpxchg`, `arch_cmpxchg_local`. Dependencies/integration: falls back to `cmpxchg_emu_u8` for 1-byte cmpxchg and rejects unsupported sizes via linker-failure stubs. Risks/study notes: only 1-byte and 4-byte cmpxchg are implemented in `__cmpxchg()` here.
