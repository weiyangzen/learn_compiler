# Research: sources/bpf-next/drivers/clocksource/timer-riscv.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-riscv.c`
This is the architectural RISC-V timer driver, using `time/timeh` or SSTC CSRs for reads and SBI or `stimecmp` for event programming. Important symbols are `riscv_clock_next_event()`, `riscv_clock_event_stop()`, percpu `riscv_clock_event`, `riscv_clocksource`, `riscv_timer_init_common()`, and the DT/ACPI init shims; dependencies are RISC-V SBI/CSR helpers, irqdomain mapping to `RV_IRQ_TIMER`, CPU hotplug, and the `riscv_timebase` platform constant. Integration role: every hart gets a local oneshot clockevent, while the architectural counter is the 64-bit global clocksource/sched_clock. Risks/study notes: wakeup capability is platform-described, SSTC availability changes rating and programming path, and interrupt mapping is done against the CPU interrupt controller rather than a device-local IRQ resource.
