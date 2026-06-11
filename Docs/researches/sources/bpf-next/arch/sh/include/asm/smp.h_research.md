# Research: sources/bpf-next/arch/sh/include/asm/smp.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/smp.h`
- Purpose/key symbols: SH SMP-facing API: CPU number/logical maps, IPI message enum, per-CPU state, call-function IPI senders, hotplug helpers, hardware CPU ID, and OF CPU-method declaration macro.
- Dependencies/integration/risks: Integrates thread-info CPU field, percpu state, and `plat_smp_ops`. Risk is broad SMP correctness: mappings and message dispatch are fundamental scheduler/IRQ plumbing.
