# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_cm_common.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_cm_common.c`
DCN3 color-management helper layer updates the DCN1 CM logic for new hardware semantics: `cm_helper_program_gamcor_xfer_func()` writes different region-end fields, `cm3_helper_translate_curve_to_hw_format()` supports `TRANSFER_FUNCTION_HLG` and DCN3’s 257-point model, and `cm3_helper_convert_to_custom_float()` adapts end-point/base conversions for the newer LUT format. Risks/study notes: fixpoint and floating LUT paths diverge more sharply than DCN1, out-of-bounds failures often return `false` silently, and `is_rgb_equal()` is a useful hint that some later programming paths may special-case grayscale-equivalent LUTs.
