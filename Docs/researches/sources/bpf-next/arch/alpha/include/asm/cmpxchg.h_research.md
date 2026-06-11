# Research: sources/bpf-next/arch/alpha/include/asm/cmpxchg.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/cmpxchg.h`
- Purpose: Alpha exchange and compare-exchange primitives for 8/16/32/64-bit objects.
- Important symbols/config: `____xchg_u{8,16,32,64}`, `____cmpxchg_u{8,16,32,64}`, dispatchers `____xchg`/`____cmpxchg`, `arch_xchg`, `arch_cmpxchg`, local variants, bad-pointer linker traps.
- Dependencies: Alpha LL/SC instructions and barrier semantics; used by atomics and locking code.
- Integration role: core RMW primitive layer for lock-free updates and generic cmpxchg-based helpers.
- Risks: sub-word operations rewrite full 64-bit aligned words via insert/extract/mask sequences, so alignment and aliasing assumptions matter. Fully ordered variants sandwich operations with `smp_mb()`.
- Study notes: compare local vs ordered forms carefully; the architecture exposes both because Alpha’s memory ordering needs are stronger than on many CPUs.
