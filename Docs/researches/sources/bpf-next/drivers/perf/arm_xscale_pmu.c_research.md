# Research: sources/bpf-next/drivers/perf/arm_xscale_pmu.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_xscale_pmu.c`
- Purpose: ARMv5 XScale PMU backend, split between xscale1 (2 event + 1 cycle counter) and xscale2 (4 event + 1 cycle counter), with separate register layouts but shared event maps.
- Important symbols/config: `xscale_perf_map`/`xscale_perf_cache_map`; two register-model implementations (`xscale1pmu_*` and `xscale2pmu_*`) with distinct PMNC/overflow/event-select/int-enable accessors; `xscale_map_event()` feeds the generic mapper with raw mask `0xFF`.
- Dependencies/integration: selected by `xscale_pmu_probe_table` CPU-ID matching via `arm_pmu_device_probe(..., probe_table)` rather than OF compatibles; integrates through standard `arm_pmu` callbacks and common period/update helpers.
- Risks/study notes: xscale1 comments call out a hardware erratum where an existing overflow flag can be lost on a second overflow; xscale2 keeps separate overflow and interrupt-enable registers, so disable paths must clear both event selection and pending overflow bits; both variants are small fixed-counter PMUs, so allocation pressure and event conflicts are simple but frequent.
