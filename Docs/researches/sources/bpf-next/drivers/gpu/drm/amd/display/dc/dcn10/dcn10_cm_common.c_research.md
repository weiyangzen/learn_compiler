# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.c`
Shared DCN1 color-management helpers program CSC matrices, transfer-function region registers, and convert software transfer curves into hardware PWL/custom-float form. Key entry points are `cm_helper_program_color_matrices()`, `cm_helper_program_xfer_func()`, `cm_helper_convert_to_custom_float()`, `cm_helper_translate_curve_to_hw_format()`, and `cm_helper_translate_curve_to_degamma_hw_format()`; they depend heavily on `reg_helper` macros, fixed-point math, `custom_float`, and `dc_transfer_func`/`pwl_params` layouts. Risks/study notes: many conversions hard-fail with `BREAK_TO_DEBUGGER()`, bounds checking is uneven, fixpoint mode truncates deltas with warning-only precision loss, and the `arr_curve_points` offset-building loop uses unusual `k`/`i` indexing that is worth verifying against the structure layout.
