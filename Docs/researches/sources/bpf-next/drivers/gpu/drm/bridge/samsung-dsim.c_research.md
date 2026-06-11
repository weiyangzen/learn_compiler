# Research: sources/bpf-next/drivers/gpu/drm/bridge/samsung-dsim.c

Source group: `group-001618-4fdd5158356c`
Grouped report: `Docs/researches/groups/group-001618-4fdd5158356c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/samsung-dsim.c`
- Purpose: Register-level Samsung DSIM MIPI DSI host/bridge driver shared across several SoC variants, including Exynos families and NXP i.MX8M variants.
- Important symbols/config: The large macro block defines the DSIM register ABI. `struct samsung_dsim_driver_data` tables (`exynos*_dsi_driver_data`, `imx8mm_dsi_driver_data`) provide per-SoC register offsets, timing constants, clock topology, PLL field locations, and hardware quirks. `samsung_dsim_types[]` selects one by `hw_type`.
- Core control flow: PLL and clock setup are handled by `samsung_dsim_pll_find_pms()`, `samsung_dsim_set_pll()`, and `samsung_dsim_enable_clock()`. Link configuration happens in `samsung_dsim_init_link()` and `samsung_dsim_set_display_mode()`. Packet TX/RX uses a queued transfer engine (`samsung_dsim_transfer_*`) driven by FIFO interrupts and completions.
- Dependencies: MMIO accessors, clocks, regulators, PHY, threaded IRQs, MIPI DSI host APIs, DRM bridge APIs, panel/bridge discovery, and `phy_mipi_dphy_get_default_config_for_hsclk()` for non-legacy timing calculation.
- Integration role: Acts as both `mipi_dsi_host` and `drm_bridge`. `samsung_dsim_host_attach()` discovers the downstream panel/bridge from either a child node or OF graph; `samsung_dsim_probe()` exposes exported helpers for glue drivers and also registers an i.MX platform driver directly.
- Risks: The implementation is very table-driven, so wrong `driver_data` breaks the whole controller. Error handling is inconsistent in the visible code: `samsung_dsim_init()` ignores return values from `samsung_dsim_enable_clock()` and `samsung_dsim_init_link()`, so initialization failures can be lost. The transfer engine depends on interrupts arriving correctly; missed IRQs fall back to timeout-based cleanup.
- Study notes: Read it in layers: variant tables first, then PLL/clock code, then link setup, then transfer queue/IRQ handling. `samsung_dsim_atomic_check()` is notable for i.MX sync-polarity fixups and HFP lane-alignment correction.
