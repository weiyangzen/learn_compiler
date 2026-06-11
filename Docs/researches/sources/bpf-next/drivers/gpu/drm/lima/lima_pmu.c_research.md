# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_pmu.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_pmu.c`
Purpose: power-management unit support for powering GPU sub-blocks up/down. Key symbols: `lima_pmu_wait_cmd()`, `lima_pmu_get_ip_mask()` with Mali-400 vs Mali-450 differences, `lima_pmu_hw_init()` power-up, and `lima_pmu_hw_fini()` power-down. Dependencies: PMU registers and IP presence map from `lima_device`. Integration role: device-wide power sequencing during init/suspend/resume/fini. Risks/study notes: power mask computation is topology- and generation-specific; Mali-400 has a special case where powering all domains off produces no interrupt, so teardown skips waiting.
