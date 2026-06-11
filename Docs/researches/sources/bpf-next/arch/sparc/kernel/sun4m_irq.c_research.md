# Research: sources/bpf-next/arch/sparc/kernel/sun4m_irq.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sun4m_irq.c`
- Purpose: sun4m interrupt-controller and timer backend for onboard/SBUS/VME IRQ mapping and masking.
- Important symbols: register maps `sun4m_irq_percpu[]` / `sun4m_irq_global`, `sun4m_imask[]`, `sun4m_build_device_irq()`, `sun4m_mask_irq()/unmask_irq()`, `sun4m_init_timers()`, `sun4m_init_IRQ()`, `sun4m_nmi()`.
- Dependencies: OF `"interrupt"`/`"counter"` nodes, SBUS register accessors, generic IRQ allocation/linking, and `sparc_config`.
- Integration role: translates OF IRQ encodings into hardware mask bits, exposes clock/timer operations, and provides support hooks later used by `sun4m_smp.c`.
- Risks/study: many IRQ semantics are encoded in the static `sun4m_imask[]` table; global vs per-CPU masking is decided by `real_irq < OBP_INT_LEVEL_ONBOARD`; NMI path is diagnostic and halts the machine.
