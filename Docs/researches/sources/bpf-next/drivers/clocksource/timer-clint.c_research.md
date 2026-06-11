# Research: sources/bpf-next/drivers/clocksource/timer-clint.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-clint.c`
- Purpose: RISC-V CLINT driver providing a 64-bit MMIO clocksource/sched_clock, per-CPU one-shot timer events, and SMP IPIs through the same block.
- Important symbols: `clint_get_cycles64()`, `clint_rdtime()`, `clint_clock_next_event()`, `clint_timer_interrupt()`, `clint_timer_starting_cpu()`, `clint_ipi_interrupt()`, `clint_timer_init_dt()`.
- Dependencies/configuration: DT MMIO + IRQs for `RV_IRQ_TIMER` and `RV_IRQ_SOFT`, percpu IRQs, CPU hotplug, RISC-V CSR manipulation (`IE_TIE`), and optional IPI mux setup on SMP.
- Integration role: init validates that the described interrupts are timer/soft IRQs, maps the CLINT, registers the 64-bit clocksource and sched_clock, requests percpu timer IRQs, optionally wires chained IPI handling, then enables per-CPU clockevents on CPU start.
- Risks: 32-bit builds rely on stable lo/hi rereads for `mtime`; interrupt mapping must resolve both timer and soft IRQ domains or init aborts. The driver assumes `riscv_timebase` as the authoritative frequency.
- Study notes: next-event programming writes `mtimecmp` for the current hart and reenables timer interrupts in `CSR_IE`. In M-mode builds it also exports the public `clint_time_val` pointer.
