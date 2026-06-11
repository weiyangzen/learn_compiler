# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn31/dcn31_dccg.c

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn31/dcn31_dccg.c`
- Purpose: DCN3.1 DCCG implementation for AMD display clock routing and DTO programming. It fills a `dccg_funcs` vtable and provides the `dccg31_create()` constructor.
- Important symbols: `dccg31_update_dpp_dto()` programs per-DPP DTO phase/modulo from `ref_dppclk`; `dccg31_set_dtbclk_dto()` derives DTBCLK rate from ODM/DSC/pixel encoding; `dccg31_set_audio_dtbclk_dto()` selects audio DTO source; `dccg31_set_physymclk()`, `dccg31_enable/disable_symclk32_{se,le}()`, `dccg31_set_dpstreamclk()` manage PHY/HPO stream clocks; `dccg31_read_reg_state()` snapshots a large register surface for debug.
- Dependencies: heavy use of register helper macros (`REG_UPDATE`, `REG_SET_2`, `REG_WAIT`, `REG_READ`), shared `struct dcn_dccg`, common DC state (`ctx->dc->debug.root_clock_optimization`), and reused DCN2 helpers such as `dccg2_set_fifo_errdet_ovr_en`.
- Integration role: this is the base implementation reused directly or partially by later generations; several newer files delegate init, DTO, audio, symclk, and register-dump behavior back to these routines.
- Risks: many paths are instance-switch based and fail with `BREAK_TO_DEBUGGER()` on unexpected indices; `dccg31_set_dpstreamclk()` ignores `dp_hpo_inst`; DTO math clamps `phase` to `0xff`; Yellow Carp B0 gets a special PHYD32 remap in `get_phy_mux_symclk()`, so ASIC-specific behavior is embedded here.
- Study notes: `dccg31_init()` is a good entry point for boot-time safety defaults, and `dccg31_set_dtbclk_dto()` shows the core “enable DTO, wait for status, then switch source” sequencing pattern reused across generations.
