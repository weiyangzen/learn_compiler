# Research: sources/bpf-next/arch/loongarch/include/asm/cmpxchg.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cmpxchg.h`
Core exchange and compare-exchange implementation using AMO or LL/SC. Important symbols are `arch_xchg`, `arch_cmpxchg[_local]`, small-size emulation via aligned 32-bit words, 64-bit helpers, and optional 128-bit `sc.q` support under `CONFIG_AS_HAS_SCQ_EXTENSION`. This is foundational for atomics/local counters/futexes; major risks are subtle memory semantics and a visible code smell: `__xchg_llsc_asm` hardcodes `ll.w/sc.w`, which looks unsafe for the 64-bit non-AMO path.
