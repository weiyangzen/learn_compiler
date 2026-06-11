# Research: sources/bpf-next/arch/powerpc/include/asm/simple_spinlock.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/simple_spinlock.h`
- Inline implementation of non-queued spinlocks and rwlocks for PowerPC.
- Key mechanisms are `lwarx`/`stwcx.` loops, PPC acquire/release barriers, `LOCK_TOKEN` ownership encoding on PPC64, hypervisor-yield integration via `splpar_spin_yield()` / `splpar_rw_yield()`, and HMT low/medium hints while spinning.
- Dependencies include IRQ flags, KCSAN, paravirt/shared-processor detection, PACA, synchronization/barrier macros, and lock type definitions from `simple_spinlock_types.h`.
- Risks/study notes: lock ownership encoding differs by endianness on PPC64; rwlocks use signed lock values with negative writer tokens; yielding only helps on shared processors, and memory ordering depends on the barrier macros from `synch.h`.
