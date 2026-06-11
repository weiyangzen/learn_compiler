# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_pp_smu.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_pp_smu.h`
- Purpose/integration: power-play / SMU interface definitions for display-driven clock, watermark, voltage, and pstate coordination across multiple ASIC families.
- Key symbols/deps: versioned structs `pp_smu_funcs_rv/nv/rn/vgh` expose family-specific callbacks like `set_display_count`, `set_wm_ranges`, `get_maximum_sustainable_clocks`, `set_voltage_by_freq`, `get_dpm_clock_table`; shared payload types include watermark sets and DPM clock tables.
- Risks/study notes: strongly ABI-shaped header with copied firmware structs and family splits; callers must dispatch on `pp_smu_ver` correctly because available callbacks and semantics differ materially by generation.
