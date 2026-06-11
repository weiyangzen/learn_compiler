# Research: sources/bpf-next/drivers/cpufreq/longrun.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/longrun.c`
- Purpose: cpufreq driver for Transmeta LongRun-capable CPUs, programming policy as percentage bounds rather than direct frequency steps.
- Important symbols: `longrun_low_freq`/`longrun_high_freq`, `longrun_get_policy()`, `longrun_set_policy()`, `longrun_determine_freqs()`, and `longrun_driver`.
- Key logic: reads/writes `MSR_TMTA_LONGRUN_FLAGS` and `MSR_TMTA_LONGRUN_CTRL`; converts min/max kHz to percent bounds; discovers low/high frequency either through the LRTI interface or by probing current performance percentage and solving the linear relation.
- Dependencies/configuration: Transmeta-specific CPUID leaves and MSRs, cpufreq setpolicy flow rather than target-index tables.
- Integration role: exposes a standard cpufreq policy interface backed by LongRun firmware/microcode abstractions.
- Risks: percentage/frequency conversion assumes the documented linear model; fallback discovery path depends on transient control writes and heuristics when LRTI is absent.
- Study notes: this driver is structurally simpler than most table-based ones; the nontrivial part is `longrun_determine_freqs()`.
