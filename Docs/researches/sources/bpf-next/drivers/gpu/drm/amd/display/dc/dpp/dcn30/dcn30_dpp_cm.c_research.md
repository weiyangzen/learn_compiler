# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp_cm.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp_cm.c`
- Purpose: DCN3.0 color-management implementation for gamma-correction LUT, CM dealpha/bias, HDR multiplier, and gamut remap programming/readback.
- Important symbols: `dpp3_enable_cm_block`, `dpp30_get_gamcor_current`, `dpp3_program_gamcor_lut`, `dpp3_power_on_gamcor_lut`, `dpp3_program_cm_dealpha`, `dpp3_program_cm_bias`, `dpp3_cm_set_gamut_remap`, `dpp3_cm_get_gamut_remap`.
- Dependencies: `dcn30_dpp.h` register model, `dcn30_cm_common.h` helper routines, and matrix conversion helpers `convert_float_matrix` / `convert_hw_matrix`.
- Integration role: supplies CM callbacks used by `dcn30_dpp_funcs` and later reused by newer generations that keep the same CM block behavior.
- Risks: gamma path has a misspelled helper name (`dpp3_program_gammcor_lut`); gamut-remap logic is partly comment-driven and lightly abstracted; power sequencing changes behavior when `ips_v2_support` is set.
- Study notes: LUT programming is split into metadata register programming via `cm_helper_program_gamcor_xfer_func` and bulk sample writes via `CM_GAMCOR_LUT_DATA`.
