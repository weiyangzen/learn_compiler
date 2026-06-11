# Research: sources/bpf-next/arch/sparc/kernel/hvtramp.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/hvtramp.S`
Purpose: physical-address startup trampoline for CPUs launched by the hypervisor. Important symbols: `hv_cpu_startup`, descriptor fields `HVTRAMP_DESCR_*`, mapping loop invoking `HV_FAST_MMU_MAP_PERM_ADDR`, queue registration follow-ups, `smp_callin()`. Dependencies: Sun4v hypervisor MMU enable path, scratchpad registers, `sparc64_ttable_tl0`, trap-block and per-CPU initialization routines. Integration role: secondary CPUs execute here before normal virtual-memory/kernel state exists; it programs minimal mappings, enables the MMU, sets thread/stack state, registers mondo queues, then joins SMP bring-up. Risks/study notes: this code runs in a very constrained environment; no ordinary kernel facilities are available until after MMU enable and stack/thread setup.
