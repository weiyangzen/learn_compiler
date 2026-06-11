# Research: sources/bpf-next/arch/powerpc/include/asm/local.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/local.h`
PowerPC implementation of `local_t`: PPC64 gets irq/PMU-masked non-atomic local ops implemented by direct updates with `powerpc_local_irq_pmu_save/restore`, while non-PPC64 falls back to `asm-generic/local.h`. Important symbols are `local_add/sub`, return variants, cmpxchg/xchg/try_cmpxchg, and `local_add_unless`. Integration role is per-CPU local counter support optimized for PPC64 semantics. Risk/study note: these are only locally atomic via interrupt masking, not SMP-global atomics.
