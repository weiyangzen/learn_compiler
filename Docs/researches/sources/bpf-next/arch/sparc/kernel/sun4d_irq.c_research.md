# Research: sources/bpf-next/arch/sparc/kernel/sun4d_irq.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sun4d_irq.c`
- Purpose: sun4d interrupt controller implementation for SS1000/SC2000, including SBUS dispatch, timer setup, IRQ masking, and device IRQ construction.
- Important symbols: `sun4d_handler_irq()`, `sun4d_sbus_handler_irq()`, `sun4d_mask_irq()/unmask_irq()`, `_sun4d_build_device_irq()`, `sun4d_init_timers()`, `sun4d_init_sbi_irq()`, `sun4d_init_IRQ()`.
- Dependencies: BW/SBI hardware helpers (`bw_*`, `acquire_sbi`, `release_sbi`, `set_sbi_tid`), OF properties (`board#`, `device-id`, `reg`), generic IRQ core, and `sparc_config`.
- Integration role: wires platform-specific hardware into generic Linux IRQ/timer abstractions, including clockevent/clocksource feature flags and timer IRQ registration.
- Risks/study: SBUS pending-bit clearing is explicitly noted as potentially double-acking; SMP masking uses `sun4d_imsk_lock`; timer init patches trap-table entries for level-14 ticker behavior.
