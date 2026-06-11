# Research: sources/bpf-next/arch/alpha/include/asm/local.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/local.h`
Purpose: Alpha `local_t` implementation on top of `atomic_long_t`, with some custom LL/SC arithmetic. Key symbols: `local_t`, `local_add_return()`, `local_sub_return()`, `local_try_cmpxchg()`, `local_add_unless()`. Depends on atomic/percpu infrastructure. Risks/study: fastpath macros at the end are suspicious, especially `__local_dec(l)` incrementing instead of decrementing; that looks like a visible bug or at least something to verify against callers.
