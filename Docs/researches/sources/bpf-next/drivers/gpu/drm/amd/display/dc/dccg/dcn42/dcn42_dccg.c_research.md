# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn42/dcn42_dccg.c

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn42/dcn42_dccg.c`
- Purpose: DCN4.2 delta layer over DCN4.01/DCN3.5, mainly changing add/drop-pixel registers, global FGCG handling, physymclk gating policy, and FIFO resync flow.
- Important symbols: `dccg42_otg_add_pixel()` / `dccg42_otg_drop_pixel()` write `OTG_ADD_DROP_PIXEL_CNTL` instead of per-OTG pixel-rate-control bits; `dccg42_enable_global_fgcg()` respects `debug.disable_clock_gate`; `dccg42_set_physymclk()` explicitly toggles root-gate-disable bits around PHY clock enable/disable; `dccg42_trigger_dio_fifo_resync()` pulses `RESYNC_FIFO_LEVEL_ADJUST_EN` and waits for `DISPCLK_FREQ_RAMP_DONE`.
- Dependencies: directly reuses DCN4.01 DP DTO, DTBCLK_P, DPSTREAMCLK, LE clock, and pixel-rate-div getter logic, plus DCN3.5 DPP/DSC/symclk helpers.
- Integration role: acts as a thin override generation: only a handful of callbacks change, while most functional behavior is inherited from DCN3.5/DCN4.01 code.
- Risks: `dccg42_set_pixel_rate_div()` no longer waits for dentist-change completion after writing the divider; the separate resync helper must therefore be used correctly by callers. `dccg42_init()` force-disables all PHY root gating when physymclk optimization is off, which is different from older per-instance toggles.
- Study notes: the constructor uses raw `kzalloc(..., GFP_KERNEL)` instead of `kzalloc_obj`, a small implementation difference from most earlier generations.
