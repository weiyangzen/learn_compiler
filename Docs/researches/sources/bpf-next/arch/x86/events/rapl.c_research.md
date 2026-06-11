# Research: sources/bpf-next/arch/x86/events/rapl.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/rapl.c`
- Purpose: implements Intel/AMD RAPL energy counters as perf PMUs (`power` and optionally `power_core`) with polling-based accumulation of free-running MSR counters.
- Important symbols/config: `rapl_pmu`, `rapl_pmus`, `rapl_model`; `RAPL_EVENT_MASK`, `RAPL_CNTR_WIDTH`; event init/start/stop/read callbacks; model tables (`model_snb`, `model_spr`, `model_amd_hygon`); per-domain MSR tables via `struct perf_msr`; sysfs `events`/`format` groups; `rapl_check_hw_unit()` computes scaling and timer period.
- Dependencies/integration: depends on perf core PMU registration, topology helpers for package/die/core scoping, `perf_msr_probe()` for feature detection, and x86 MSR interfaces. Exposes counters through sysfs event descriptors and perf PMU callbacks.
- Risks/study notes: events are system-wide only, no sampling, and use 32.32 fixed-point Joule scaling. Scope handling differs by vendor. There is a visible validation oddity in the core-scope branch: it bounds `cfg` against `NR_RAPL_PKG_DOMAINS + 1` instead of the core-domain max, so that path deserves scrutiny. Also note unit quirks for HSW DRAM and SPR PSYS.
