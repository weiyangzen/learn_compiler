# Research: sources/bpf-next/arch/x86/kernel/tsc.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/tsc.c`
Purpose: core x86 TSC bring-up, calibration, sched_clock conversion, clocksource registration, cpufreq interaction, suspend/resume continuity, and watchdog/reliability policy.

- Important symbols: global `cpu_khz`, `tsc_khz`, `tsc_unstable`, `tsc_clocksource_reliable`, `tsc_force_recalibrate`; per-CPU `cyc2ns`; clocksources `clocksource_tsc_early`/`clocksource_tsc`; ART metadata `art_base_clk`/`have_art`.
- Conversion path: `__cycles_2_ns()` uses per-CPU `cyc2ns_data` latched by `seqcount_latch_t`; `__set_cyc2ns_scale()` recalculates multiplier/shift while preserving continuity via `cyc2ns_offset`.
- Calibration flow: early CPUID/MSR/PIT via `native_calibrate_cpu_early()`, later fallback/refinement via PIT+HPET/PMTimer (`pit_hpet_ptimer_calibrate_cpu()` and delayed `tsc_refine_calibration_work()`), plus optional boot params `tsc=` and `tsc_early_khz`.
- Integration: feeds `sched_clock`, delay calibration (`loops_per_jiffy`, `use_tsc_delay()`), LAPIC timer period, clocksource/vDSO mode, and calls into `tsc_sync` helpers (`tsc_store_and_check_tsc_adjust()`, `tsc_verify_tsc_adjust()`).
- Config and feature gates: `CONFIG_PARAVIRT`, `CONFIG_CPU_FREQ`, `CONFIG_SMP`, `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_TSC`; behavior also depends on CPUID features such as `CONSTANT_TSC`, `NONSTOP_TSC`, `TSC_ADJUST`, `ART`, `TSC_KNOWN_FREQ`.
- Risks: calibration is deliberately heuristic and hardware-specific; cpufreq on SMP forces instability; suspend/resume and async TSC resets require offset repair; wrong reliability assumptions can destabilize timekeeping or watchdog behavior.
- Study notes: follow boot sequence `tsc_early_init()` -> `tsc_init()` -> `init_tsc_clocksource()`, and separately trace instability paths through `mark_tsc_unstable()` and `unsynchronized_tsc()`.
