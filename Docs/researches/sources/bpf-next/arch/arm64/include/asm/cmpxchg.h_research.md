# Research: sources/bpf-next/arch/arm64/include/asm/cmpxchg.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cmpxchg.h`
Purpose: exchange/compare-exchange/wait primitives with LL/SC and LSE dual-path generation. Key symbols: `__XCHG_CASE`, `__CMPXCHG_CASE`, `arch_xchg*`, `arch_cmpxchg*`, `arch_cmpxchg128*`, `__cmpwait_relaxed`. Depends on `asm/lse.h`, barrier macros, and alternative patching via `ARM64_LSE_ATOMIC_INSN`; integrates as the core backend for generic atomic exchange APIs. Risks/study: memory ordering differs between LL/SC and LSE paths and is encoded by macro parameters; `__cmpwait` relies on `sevl/wfe/ldxr` loops, so wakeup/progress behavior is subtle.
