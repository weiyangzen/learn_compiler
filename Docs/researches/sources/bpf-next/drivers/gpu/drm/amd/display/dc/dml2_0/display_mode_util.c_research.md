# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.c

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.c`
- Utility implementation for legacy DML: math helpers, format/rotation helpers, pipe-plane mapping helpers, and verbose debug printers for config/result/register structs.
- Important symbols:
  - Math: `dml_ceil`, `dml_floor`, `dml_min/max`, `dml_log`, `dml_pow`, `dml_round_to_multiple`.
  - Display helpers: `dml_util_is_420`, `dml_is_vertical_rotation`, `dml_get_cursor_bit_per_pixel`.
  - Topology helpers: `dml_get_num_active_planes`, `dml_get_num_active_pipes`, `dml_get_plane_idx`, `dml_get_pipe_idx`, `dml_calc_pipe_plane_mapping`.
- Dependencies are mostly the legacy DML struct definitions and debug/assert infrastructure from `display_mode_util.h`.
- Integration role: this is shared support code for mode support/programming and for driver-side diagnostics; the print functions expose nearly every config/result struct in human-readable form.
- Risks:
  - `_log(float)` type-puns `float` through `int *`, assuming IEEE-754 layout and violating strict-aliasing rules.
  - `dml_util_is_420` handles only a subset of `enum dml_source_format_class`; unsupported values assert in default, including visible enum members like `dml_444_8`, `dml_420_12`, and monochrome formats.
  - `dml_print_mode_support` appears buggy for USR retraining: it tests `&mode_lib->ms.support.USRRetrainingSupport[j]` instead of the value, making that branch effectively always true when evaluated.
  - `dml_get_num_active_planes` only checks `ViewportWidth > 0`, not height or stream binding.
- Study note: use this file to understand naming conventions and how internal computed fields map to printed diagnostics.
