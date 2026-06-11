# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.c`
- Purpose: utility/helpers for format classification, logging, pipe/plane mapping, swizzle/tile interpretation, clock-table lookup, phantom SubVP expansion, encoder/link classification, and small math helpers.
- Important symbols: `dml2_core_utils_print_mode_support_info`, `dml2_core_utils_get_stream_output_bpp`, `dml2_core_utils_pipe_plane_mapping`, `dml2_core_utils_expand_implict_subvp`, `dml2_core_utils_get_qos_param_index`, `dml2_core_utils_get_active_min_uclk_dpm_index`.
- Dependencies: relies on enums and structs from internal shared types plus `DML_ASSERT`, `DML_LOG_VERBOSE`, and float-math helpers like `math_ceil2`, `math_min2`, `math_log2_approx`.
- Integration role: glue logic used by higher-level core and PMO/DPM code to derive common facts without duplicating format/encoder/timing rules.
- Risks/study notes: `dml2_core_utils_div_rem` only reports whether there was a fractional remainder, not the numeric remainder; callers must expect that semantics. `dml2_core_utils_get_segment_horizontal_contiguous` ignores `sw_mode` and only checks `byte_per_pixel != 2`, which may be intentional but is easy to misread. Phantom SubVP expansion mutates counts and remap tables, so later code must consume the expanded config consistently.
