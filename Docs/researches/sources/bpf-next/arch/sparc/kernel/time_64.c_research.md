# Research: sources/bpf-next/arch/sparc/kernel/time_64.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/time_64.c`
- Purpose: sparc64 timer, clockevent, clocksource, delay, RTC, and cpufreq-adjusted tick infrastructure.
- Important symbols: `tick_operations`/`stick_operations`/`hbtick_operations`, `setup_sparc64_timer()`, `timer_interrupt()`, `clocksource_tick`, `sched_clock()`, `time_init_early()`, `time_init()`, RTC platform drivers.
- Dependencies: privileged `%tick/%stick` or Hummingbird MMIO timer access, hypervisor vs non-hypervisor `tlb_type`, PROM clock-frequency discovery, clockevents/clocksource core, and optional CPUFreq notifier.
- Integration role: selects the timer backend at boot, patches `get_tick` users, registers the system clocksource/clockevent, and wires various RTC device models from OF/platform code.
- Risks/study: backend selection materially changes privilege/IRQ behavior and VDSO clock mode; cpufreq updates mutate `cpu_data(cpu).clock_tick` using a per-CPU reference table rather than reprobing firmware.
