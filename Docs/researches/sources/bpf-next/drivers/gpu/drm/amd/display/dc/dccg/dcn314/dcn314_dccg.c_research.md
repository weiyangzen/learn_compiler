# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn314/dcn314_dccg.c

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn314/dcn314_dccg.c`
- Purpose: DCN3.14 variant layer. It reuses much of DCN3.1 but changes DP stream clocking, OTG pixel-rate-div handling, and DPP root-clock control.
- Important symbols: `dccg314_set_dtbclk_p_src()` routes DTBCLK_Px from refclk or DTBCLK0; `dccg314_set_dtbclk_dto()` hardcodes DTO output to pixel/4 and programs `OTG_PIXEL_RATE_DIV`; `dccg314_set_dpstreamclk()` ties DP HPO instance selection to OTG instance; `dccg314_dpp_root_clock_control()` gates DPP clocks by using DTO zero-Hz output versus max phase/modulo.
- Dependencies: reuses DCN3.1 helpers for symclk, physymclk, audio DTO, DSC, and register-dump paths; still depends on DCN2 common helpers for clock-gating support.
- Integration role: introduces the “DTBCLK_P source + DPSTREAMCLK source select + OTG pixel-rate-div” model that DCN3.2/3.5 continue to refine.
- Risks: `dccg314_trigger_dio_fifo_resync()` copies RDIVIDER into WDIVIDER without the zero guard later added in DCN3.2/3.5; `dccg314_dpp_root_clock_control()` relies on `dccg->dpp_clock_gated[dpp_inst] != clock_on` semantics that are easy to misread; DTO disable path forces `PIPE_DTO_SRC_SEL` to `1`.
- Study notes: this file is best read as a delta against `dcn31_dccg.c`; most behavioral changes are in pixel-rate-div handling and dpstream source selection.
