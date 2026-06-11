# Research: sources/bpf-next/tools/arch/x86/include/asm/cmpxchg.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/cmpxchg.h`
- Purpose: size-generic x86 compare-and-exchange helper layer for tools.
- Important symbols and deps: `__raw_cmpxchg`, `__cmpxchg`, `cmpxchg`, size-case macros `__X86_CASE_*`, and compile-time/link-time misuse trap `__cmpxchg_wrong_size()`.
- Integration/risk/study notes: this is a macro-heavy interface that dispatches on `sizeof(*ptr)` and emits the matching `cmpxchg{b,w,l,q}`. The 32-bit build intentionally marks 64-bit case as dead code, so unsupported sizes fail loudly rather than silently truncating.
