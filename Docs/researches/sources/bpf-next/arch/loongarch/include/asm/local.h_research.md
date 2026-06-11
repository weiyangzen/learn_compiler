# Research: sources/bpf-next/arch/loongarch/include/asm/local.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/local.h`
Implements `local_t` on top of `atomic_long_t`, including fast local add/sub/inc/dec and return/test/cmpxchg helpers. It selects AMO or LL/SC backends for `local_add_return`/`local_sub_return`, reuses atomic-long helpers elsewhere, and defines low-level `__local_*` macros for percpu usage. Integration is local per-CPU-style counters; a visible risk is that `__local_dec(l)` increments instead of decrementing, which looks like a real bug or at least a dangerous typo.
