# Research: sources/bpf-next/arch/sparc/kernel/nmi.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/nmi.c`
Purpose: pseudo-NMI watchdog for sparc64 built on profiling counter overflow interrupts rather than a true NMI line. Important symbols are `perfctr_irq()`, `nmi_active`, `start_nmi_watchdog()`, `stop_nmi_watchdog()`, `check_nmi_watchdog()`, and hardlockup entry points `watchdog_hardlockup_enable()/disable()`. Dependencies include `pcr_ops` for performance counter programming, `kstack.h` hardirq-stack helpers, `notify_die()`, per-CPU counters (`last_irq_sum`, `alert_counter`, `nmi_touch`), and reboot notifier registration. Integration role: feeds Linux hard lockup watchdog infrastructure, counting periodic pseudo-NMI hits and panicking/warning if IRQ activity stops progressing. Risks/study notes: NMI state is tri-valued (`>0`, `0`, `-1`), setup actively self-tests watchdog delivery, and the handler temporarily disables/re-enables PCR-based NMI generation around processing.
