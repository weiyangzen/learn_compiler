# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_devfreq.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_devfreq.c`
Purpose: GPU devfreq/DVFS integration for Lima. Key symbols: utilization accounting with `busy_time`, `idle_time`, `busy_count`; `lima_devfreq_target()` via OPP core; `lima_devfreq_get_dev_status()`; init/fini; and `record_busy/idle`, `resume/suspend`. Dependencies: clocks, devfreq, OPP core, optional thermal cooling device, and busy/idle hooks from execution paths elsewhere. Integration role: optional performance scaling layer attached when DT supplies `operating-points-v2`. Risks/study notes: debug print divides by `status->total_time / 100`, so extremely small totals could be awkward; correctness depends on all execution paths balancing `record_busy()`/`record_idle()`.
