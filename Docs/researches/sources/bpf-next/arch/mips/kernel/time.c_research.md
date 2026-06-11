# Research: sources/bpf-next/arch/mips/kernel/time.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/time.c`
- Purpose: common MIPS time initialization plus CPU-frequency notifier logic to rescale delay calibration values.
- Important symbols: per-CPU/global LPJ reference storage, `cpufreq_callback()`, `cpufreq_notifier`, exported `rtc_lock`, `perf_irq`, `mips_hpt_frequency`, `cpu_has_mfc0_count_bug()`, and `time_init()`.
- Configuration behavior: `CONFIG_CPU_FREQ` adds the notifier path; `time_init()` chooses whether the R4K Count register is safe as a clocksource based on `mips_clockevent_init()` and a CPU-specific count-read erratum check.
- Dependencies/integration: sits between platform `plat_time_init()`, clockevent/clocksource setup, cpufreq transitions, and exported timing symbols used elsewhere.
- Risks: LPJ scaling assumes frequency-change notifications are correct and that old frequency is stable as a reference; the count-register bug heuristic is CPU-type based and deliberately conservative.
- Study notes: `mips_hpt_frequency` is central to timer and counter-sync code elsewhere in this manifest.
