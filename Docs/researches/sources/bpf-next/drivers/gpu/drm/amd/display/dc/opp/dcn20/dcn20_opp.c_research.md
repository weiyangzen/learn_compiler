# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.c`
- Purpose: DCN2.0 OPP extension that adds the display pattern generator (DPG), 4:2:2 left-edge extra-pixel handling, and richer register-state reporting while reusing DCN10 format programming.
- Important symbols: `opp2_set_disp_pattern_generator`, `opp2_program_dpg_dimensions`, `opp2_dpg_set_blank_color`, `opp2_dpg_is_blanked`, `opp2_dpg_is_pending`, `opp2_program_left_edge_extra_pixel`, `opp2_get_left_edge_extra_pixel_count`, `opp2_read_reg_state`, `dcn20_opp_construct`, vtable `dcn20_opp_funcs`.
- Dependencies: reuses `opp1_*` functions from DCN10, consumes DP test pattern enums, `tg_color`, pixel encoding enums, and debug flag `force_chroma_subsampling_1tap`.
- Integration role: this is the generation where OPP starts owning test-pattern generation and chroma-edge compensation, so later code can invoke those through the common `opp_funcs`.
- Risks: DPG blank detection only checks `DPG_EN` and double-buffer pending, not the actual programmed mode. Pattern-generation logic defaults unsupported depths to 8bpc. Left-edge compensation is gated on `!is_primary`, so ODM/topology assumptions matter.
- Study notes: this file shows the AMD pattern of extending a generation by composing the earlier vtable with a few overrides rather than replacing the full block behavior.
