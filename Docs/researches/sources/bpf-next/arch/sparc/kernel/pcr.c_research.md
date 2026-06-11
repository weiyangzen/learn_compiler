# Research: sources/bpf-next/arch/sparc/kernel/pcr.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pcr.c`
- Purpose: generic sparc64 performance-counter backend used by perf, oprofile, and the NMI watchdog.
- Important symbols: `deferred_pcr_work_irq()` and `arch_irq_work_raise()` defer work from PIL 15 counter interrupts; `direct_pcr_ops`, `n2_pcr_ops`, `n4_pcr_ops`, `n5_pcr_ops`, `m7_pcr_ops` define chip-specific register access and NMI settings; `register_perf_hsvc()` negotiates sun4v perf HV services; `pcr_arch_init()` selects `pcr_ops` and starts NMI infrastructure.
- Dependencies/config: depends on SPARC register access, sun4v perf hypercalls, `tlb_type`, `sun4v_chip_type`, and `nmi_init()`.
- Integration role: exports the active `pcr_ops` used by `perf_event.c` and other performance-counter users.
- Risks: unsupported CPU types return `-ENODEV`; hypervisor registration is required on sun4v and failure disables PMU support; some chips use direct register writes while others must go through HV services.
- Study notes: Niagara2+ alters the NMI reload period and may route `%pcr` writes through hypervisor perf registers when specific trace bits are set.
