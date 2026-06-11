# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_spl_translate.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_spl_translate.c`
- Purpose: translates between DC pipe/plane/stream structures and the separate SPL scaler library’s input/output structs.
- Important symbols/config: callback tables `dcn2_spl_callbacks`/`dcn32_spl_callbacks`/`dcn401_spl_callbacks`; `translate_SPL_in_params_from_pipe_ctx` populates SPL rectangles, taps, rotation, ODM/MPC slice info, debug overrides, EASF/sharpness/LLS/cositing/TF preferences; `translate_SPL_out_params_to_pipe_ctx` writes scaler program output back into `pipe_ctx->plane_res.scl_data`.
- Dependencies/integration/risk: depends on `dc_spl_translate.h` and DCN-specific DPP headers for line-buffer partition calculators; it is the adapter layer between DC core state and SPL. Visible risk: tap translation is asymmetric (`populate_taps_from_spltaps` adds 1 back), so the code relies on an undocumented SPL “stored minus one” convention.
