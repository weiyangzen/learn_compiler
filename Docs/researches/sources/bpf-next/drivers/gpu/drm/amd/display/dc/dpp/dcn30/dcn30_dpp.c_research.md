# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.c`
- Purpose: core DCN3.0 DPP implementation for format conversion, post-CSC/pre-degamma, scaler tap selection, cursor setup, LUT programming, deferred low-power updates, and object construction.
- Important symbols: `dpp30_read_state`, `dpp30_read_reg_state`, `dpp3_program_post_csc`, `dpp3_set_pre_degam`, `dpp3_cnv_setup`, `dpp3_get_optimal_number_of_taps`, `dpp3_program_blnd_lut`, `dpp3_program_shaper`, `dpp3_program_3dlut`, `dcn30_dpp_funcs`, `dpp3_construct`, `dpp3_should_bypass_post_csc_for_colorspace`.
- Dependencies: register access macros from `reg_helper.h`; register/field tables from `dcn30_dpp.h`; fixed-point helpers from `basics/conversion.h`; color-matrix/LUT helpers from `dcn30_cm_common.h`; shared DPP helpers such as `dpp1_*`, `dpp2_*`, `dscl2_calc_lb_num_partitions`.
- Integration role: installs the DCN3.0 `dpp_funcs` vtable and `dpp_caps`, then drives hardware register programming for the display pipe processor.
- Risks: heavy use of hardcoded pixel-format IDs and LUT mode values; multiple optional-register guards (`if (REG(...))`) imply per-ASIC variability; deferred power-down paths assert if mode changed before vupdate; large duplicated RAM-A/RAM-B programming blocks are easy to drift.
- Study notes: the recurring design pattern is double-buffered state selection between RAM A/B or ICSC/COMA, then flipping the active selector on the next frame boundary.
