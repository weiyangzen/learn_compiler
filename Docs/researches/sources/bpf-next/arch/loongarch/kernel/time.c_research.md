# Research: sources/bpf-next/arch/loongarch/kernel/time.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/time.c`
- Implements the constant counter clocksource and per-CPU clockevent device backed by LoongArch timer CSRs.
- `constant_clockevent_init()` wires a per-CPU `clock_event_device`, requests the timer IRQ once, registers CPU hotplug start/dying callbacks, syncs counters, and computes `lpj_fine`.
- State transitions (`constant_set_state_oneshot/periodic/shutdown`) update `LOONGARCH_CSR_TCFG` under `state_lock`; `constant_timer_interrupt()` clears `CSR_TINTCLR_TI` and calls the per-CPU event handler.
- `constant_clocksource_init()` registers a 64-bit continuous clocksource and `sched_clock`; `time_init()` picks `const_clock_freq`, initializes offset synchronization via `CNTC`, and calls `pv_time_init()`.
- Risks/study notes: `timer_irq_installed` is a plain static flag, so initialization ordering assumes serialized bring-up; `init_offset`/`sync_counter()` are central to cross-CPU counter alignment.
