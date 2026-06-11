# Research: sources/bpf-next/drivers/video/fbdev/via/hw.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/hw.c`
- Purpose: Core VIA hardware programming layer for clocks, FIFO/fetch tuning, DAC/LUT init, source routing, device power/state control, timing register loading, and top-level modeset orchestration.
- Important symbols/configuration: PLL limit tables (`cle266_pll_limits`, `k800_pll_limits`, `cx700_pll_limits`, `vx855_pll_limits`); register templates (`common_vga`, `scaling_parameters`); FIFO/fetch register descriptors; palette LUT table; source/state helpers (`via_set_source`, `via_set_state`, `via_set_sync_polarity`); timing/clock helpers (`var_to_timing`, `viafb_fill_crtc_timing`, `viafb_set_vclock`); init paths (`viafb_init_chip_info`, `init_gfx_chip_info`, `init_tmds_chip_info`, `init_lvds_chip_info`); full modeset path `viafb_setmode()`.
- Dependencies: Almost every VIA subsystem: global singleton state, clock backend (`via_clock.h`), DVI/LCD helpers, chipset tables/macros, register IO helpers, and mode tables not shown here.
- Integration role: This is the coordination hub of the VIA driver. Higher-level policy resolves desired outputs/modes, and `viafb_setmode()` performs the sequencing: screen off, device off, base register init, timing/pitch/depth/source programming, per-output modeset, sync polarity, clock state, device on.
- Risks: Very large magic-register surface with chipset-specific branches; many functions implicitly read/write global singleton state; validation is uneven and spread across other files; correctness depends on data/macros/tables outside this prompt.
- Study notes: For control flow, start with `viafb_setmode()`. For platform discovery, read `viafb_init_chip_info()` plus `init_gfx_chip_info()` and the output-interface init helpers. For signal routing, `viafb_set_iga_path()`, `via_set_source()`, and `via_set_state()` are the main pivots.
