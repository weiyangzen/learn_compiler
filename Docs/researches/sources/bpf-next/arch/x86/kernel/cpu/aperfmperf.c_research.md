# Research: sources/bpf-next/arch/x86/kernel/cpu/aperfmperf.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/aperfmperf.c`
- Purpose: APERF/MPERF sampling support for current-frequency estimation and scheduler frequency invariance on x86, with optional hybrid-capacity scaling.
- Important symbols/configuration: per-CPU `struct aperfmperf cpu_samples`, `arch_scale_freq_tick()`, `arch_freq_get_on_cpu()`, `freq_invariance_set_perf_ratio()`, `arch_enable_hybrid_capacity_scale()`, `arch_set_cpu_capacity()`, static keys `arch_scale_freq_key` and `arch_hybrid_cap_scale_key`, `bp_init_aperfmperf()`, `ap_init_aperfmperf()`.
- Dependencies: MSR APERF/MPERF reads, cpufreq fallback, scheduler capacity constants, seqcounts, syscore resume hooks, Intel-specific turbo/base ratio extraction via multiple MSRs, SMP/per-CPU infrastructure.
- Integration role: feeds `arch_freq_scale` and `arch_scale_cpu_capacity()` so the scheduler can do frequency-invariant and hybrid-aware load accounting; also backs `cpufreq/scaling_cur_freq`-style queries with APERF/MPERF-derived estimates.
- Risks: invariance setup is Intel-only in boot path shown here; stale or zero samples disable/fallback; overflow checks intentionally shut the feature off if arithmetic goes bad; hybrid scaling requires explicit enablement before setting per-CPU capacity.
- Study notes: separate the two jobs: `arch_freq_get_on_cpu()` is user-visible measurement, while `scale_freq_tick()` and related static keys are scheduler-facing invariance machinery.
