# Research: sources/bpf-next/drivers/cpufreq/powernv-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/powernv-cpufreq.c`
- Purpose: cpufreq driver for bare-metal IBM POWER (OPAL/powernv), using firmware-advertised Pstates rather than direct PLL programming. Main global structures are `powernv_freqs[]`, `powernv_pstate_info`, per-chip throttling state, and per-policy `global_pstate_info` for POWER8 ramp-down behavior.
- Mechanisms: `init_powernv_pstates()` reads `/ibm,opal/power-mgt` properties, builds a frequency table plus reverse map from pstate id to table index, and tags boost entries. Runtime uses POWER SPRs (`PMCR`, `PMSR`) via `set_pstate()`/`powernv_read_cpu_freq()`, handles OCC/thermal throttling with workqueues and notifiers, and on POWER8 independently ramps global pstate down over time with a timer and quadratic decay.
- Risks/study notes: the code mixes cpufreq policy handling, firmware topology, throttling telemetry, reboot coordination, and POWER8-specific global/local pstate semantics. Study `pstate_to_idx()`/`idx_to_pstate()`, OCC notifier flow, and gpstate timer interactions first.
