# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn32/dcn32_dccg.c

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn32/dcn32_dccg.c`
- Purpose: DCN3.2 DCCG implementation. It is structurally close to DCN3.14 but changes refclk expectations and HDMI-related DTO disable behavior.
- Important symbols: `dccg32_trigger_dio_fifo_resync()` safely mirrors dentist RDIVIDER to WDIVIDER only when nonzero; `dccg32_set_dtbclk_dto()` uses pixel/4 DTO and picks `PIPE_DTO_SRC_SEL` based on `params->is_hdmi` when disabling; `dccg32_get_dccg_ref_freq()` documents a 100 MHz expectation; `dccg32_set_dpstreamclk()` always programs DTBCLK0 as the reference source.
- Dependencies: reuses DCN3.1 init/symclk/physymclk/audio DTO helpers and DCN2 DPP DTO / common support functions.
- Integration role: serves as the DCN4.01 base for DP DTO/pixel-rate-div style, while still leaning on DCN3.1 for many common control paths.
- Risks: DPP DTO uses `dccg2_update_dpp_dto` rather than the DCN3.1 implementation; disable-path source selection depends on `is_hdmi`, so callers must fill `dtbclk_dto_params` correctly; unexpected OTG/HPO indices drop into `BREAK_TO_DEBUGGER()`.
- Study notes: compare `dccg32_set_dtbclk_dto()` with the DCN3.14 version to see the only visible behavioral delta: HDMI-aware DTO source reset.
