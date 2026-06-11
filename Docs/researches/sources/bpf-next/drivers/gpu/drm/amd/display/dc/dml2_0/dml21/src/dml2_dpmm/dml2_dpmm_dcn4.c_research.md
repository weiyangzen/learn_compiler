# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.c`
- Purpose: maps DML mode-support results into SoC/DPM minimum clocks and watermark register programming for DCN4/DCN42.
- Important symbols: `dpmm_dcn3_map_mode_to_soc_dpm`, `dpmm_dcn4_map_mode_to_soc_dpm`, `dpmm_dcn4_map_watermarks`, `dpmm_dcn42_map_watermarks`, plus internal helpers for bandwidth-to-clock conversion, DFS/non-DFS rounding, DPM-table mapping, trivial timing sync checks, and PM-feature eligibility.
- Dependencies: consumes `display_cfg->mode_support_result`, SoC QoS derate tables, clock tables, power-management parameters, and writes `dml2_display_cfg_programming`.
- Integration role: sits between core calculations and final hardware programming. It converts computed bandwidth/latency requirements into concrete UCLK/FCLK/DCFCLK/DISPCLK/DPPCLK/DTBCLK/DSCCLK values and watermark register sets.
- Risks/study notes: this file encodes a lot of policy. The comment in `round_up_and_copy_to_next_dpm` documents a fixed out-of-bounds bug for empty clock tables; that boundary is important elsewhere too. `get_displays_with_fams_mask` appears to test `plane_descriptors->overrides...` without indexing by `i`, which is suspicious because it always reads the first plane. Watermark mapping duplicates set A into B/C/D for DCN42, implying no per-set differentiation here.
