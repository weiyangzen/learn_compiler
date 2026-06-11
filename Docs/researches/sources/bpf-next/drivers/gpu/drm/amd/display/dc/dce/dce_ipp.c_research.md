# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.c`
- Purpose: DCE input pixel processor implementation for cursor programming, prescale, legacy input LUT loading, and simple degamma selection.
- Important symbols/config: `dce_ipp_cursor_set_position`, `dce_ipp_cursor_set_attributes`, `dce_ipp_program_prescale`, `dce_ipp_program_input_lut`, `dce_ipp_set_degamma`, plus SI-specific `dce60_ipp_set_degamma`; depends on `ipp_funcs`, `dc_gamma`, cursor structs, and LUT/power-control registers.
- Integration role / risks / study notes: this is the front-end color/cursor block for a pipe. Visible risks are limited validation of cursor format and gamma entry count, direct power toggling of LUT memory, and generation differences around `CURSOR2_DEGAMMA_MODE` that are handled by separate function tables.
