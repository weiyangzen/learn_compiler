# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn401/dcn401_dccg.c

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn401/dcn401_dccg.c`
- Purpose: DCN4.01 DCCG implementation, pivoting from DTBCLK DTO toward an explicit DP DTO model for non-TMDS outputs.
- Important symbols: `dccg401_update_dpp_dto()` uses `DPPCLK_CTRL` enables rather than DTO-enable bits alone; `dccg401_set_dp_dto()` computes integer + phase/modulo DTO components in Hz for DP, stores integer in `OTG_PIXEL_RATE_DIV.DPDTOx_INT`, and toggles `DP_DTO_ENABLE`; `dccg401_get/set_pixel_rate_div()` now interpret OTG fields as TMDS divide-by-2 vs divide-by-4 plus DP DTO integer state; `dccg401_enable/disable_symclk32_le()` extends LE support to four instances.
- Dependencies: reuses many DCN3.1 routines (symclk32 SE, register-state dump) and DCN2 helpers, but introduces its own DP DTO and LE handling.
- Integration role: this file changes the meaning of `OTG_PIXEL_RATE_DIV` fields and is the base behavior reused by DCN4.2 for pixel-rate-div, DP DTO, LE clocks, and DTBCLK_P source selection.
- Risks: `dccg401_update_dpp_dto()` does not check `dpp_clock_gated[]`; `dccg401_set_dp_dto()` only enables DTO for non-TMDS signals and assumes valid `refclk_hz`; `dccg401_enable_symclk_se()` conditionally supports `stream_enc_inst == 4` only if the corresponding mask bit exists, implying SKU-dependent register coverage.
- Study notes: read `dccg401_set_dp_dto()` carefully; it is the clearest visible example of DP DTO programming in this subset and differs materially from the older DTBCLK DTO flow.
