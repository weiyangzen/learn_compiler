# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.c

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.c`
- Purpose: specializes the resource layer for DCE11.2/Polaris, expanding DCE11-style construction to six pipes and combo-PHY PLL routing while removing underlay handling.
- Important symbols/config: `dce112_resource_construct()`, `dce112_res_pool_funcs`, `polaris_10_resource_cap`, `polaris_11_resource_cap`, and `link_enc_feature` are the main hardware-shaping definitions; `find_matching_pll()` maps transmitters directly to PLL objects.
- Dependencies: reuses several DCE11 helpers, especially `dce110_resource_build_pipe_hw_param()` and `dce110_find_first_free_match_stream_enc_for_link()`, but swaps in DCE11.2-specific mem input, clock source, stream-encoder masks, and HW sequencer register lists.
- Integration role: `resource_map_phy_clock_resources()` is a key difference from DCE11.0, selecting a combo PHY PLL per transmitter for non-DP links while DP/virtual use a dedicated `dp_clock_source`; `bw_calcs_data_update_from_pplib()` also programs watermark ranges back into PP/SMU.
- Risks: the caps claim `num_pll = 8` with an in-code uncertainty comment, so model-to-hardware correspondence is not fully self-documented; validation is stricter than DCE11.0 (`plane_count > 1` rejected, all video planes rejected); PPLIB clock queries have fallback and partial-success paths that can diverge from latency-aware behavior.
- Study notes: the file is useful for seeing the transitional step from shared PLLs to transmitter-bound PLL assignment, and for observing how watermark-range notification enters the resource layer.
