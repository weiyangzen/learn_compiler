# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.c

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.c`
- Purpose: DCN2 DPP top-level implementation and constructor. It wires function tables, exposes state readout, implements DCN2 CNV setup, OBUF/DSCL power sequencing, alpha keyer programming, cursor attribute setup, and DCN2 line-buffer sizing.
- Important symbols: `dpp20_read_state`, `dpp2_power_on_obuf`, `dpp2_cnv_setup`, `dscl2_calc_lb_num_partitions`, `dpp2_cnv_set_alpha_keyer`, `dpp2_set_cursor_attributes`, `dcn20_dpp_funcs`, `dcn20_dpp_cap`, and `dpp2_construct`.
- Dependencies: reuses many DCN1 routines through function pointers (`dpp1_dscl_set_scaler_manual_scale`, `dpp1_full_bypass`, `dpp1_set_cursor_position`, `dpp1_dppclk_control`); DCN2-specific CM functions come from `dcn20_dpp_cm.c`.
- Integration role: this file is the generation binding layer. It selects which inherited helpers remain valid for DCN2 and which new DCN2 routines replace them.
- Visible feature boundary: input LUT programming and regamma PWL programming are stubbed (`dpp2_dummy_program_input_lut`, `oppn20_dummy_program_regamma_pwl`), so those hooks intentionally do nothing in this file.
- Risks: `dpp2_power_on_obuf` changes shared CM memory, OBUF memory, and DSCL memory together, so call ordering matters; `dpp2_cnv_setup` force-disables cursors for some 4:2:0 formats; format-to-pixel-format mapping is tableless and manual.
