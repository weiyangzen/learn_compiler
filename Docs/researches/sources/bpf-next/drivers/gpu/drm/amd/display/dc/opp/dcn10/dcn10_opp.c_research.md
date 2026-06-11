# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.c`
- Purpose: baseline DCN1.0 output pixel processor implementation for bit-depth reduction, clamping, pixel encoding, stereo buffer programming, pipe clock control, and register-state capture.
- Important symbols: helper macros `REG`, `FN`, `CTX`; core routines `opp1_set_truncation`, `opp1_set_spatial_dither`, `opp1_set_pixel_encoding`, `opp1_set_clamping`, `opp1_set_dyn_expansion`, `opp1_program_fmt`, `opp1_program_stereo`, `opp1_pipe_clock_control`, `opp1_read_reg_state`; vtable `dcn10_opp_funcs`; constructor `dcn10_opp_construct`.
- Dependencies: uses register helper macros from `reg_helper.h`, memory free via `kfree`, runtime policy via `ctx->dc->debug.force_chroma_subsampling_1tap`, and OPP/color/timing types from the display core.
- Integration role: supplies the base `struct opp_funcs` implementation that later generations partially reuse rather than rewriting format/clamp/dither logic.
- Risks: `opp1_program_stereo` computes `active_width` with `h_border_right` subtracted twice, which is notable because `h_border_left` is not used. `opp1_set_spatial_dither` returns early for unsupported depth values after first disabling dithering, so bad params degrade silently. Dynamic expansion is limited to specific signal types.
- Study notes: most behavior is direct register programming from policy structs. Later OPP generations mainly inherit this file and layer in pattern-generator or extra-format features.
