# Research: sources/bpf-next/drivers/gpu/drm/stm/lvds.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/stm/lvds.c`
- Purpose: LVDS bridge/PHY driver for STM32MP25, including PHY PLL programming, custom pixel clock provider, LVDS link-mode configuration, and optional panel connector creation.
- Important symbols: `struct stm_lvds`, `struct lvds_phy_info`, PHY register offset tables for primary/secondary PHYs, JEIDA/VESA bitmaps, PLL helpers `lvds_pll_get_params()` / `lvds_pll_config()` / `lvds_pll_enable()`, bridge ops `lvds_attach()` / `lvds_atomic_enable()` / `lvds_atomic_disable()`.
- Dependencies: DRM bridge/panel/connector/of helpers, Linux clk/reset/MMIO/polling, media bus formats, DT graph APIs.
- Integration role: separate platform driver for `"st,stm32mp25-lvds"`; exports a pixel clock via OF clock provider and participates in the DRM bridge chain behind the STM LTDC encoder.
- Risks: probe/link-mode logic around `drm_of_lvds_get_dual_link_pixel_order()` is subtle and DT-dependent; some register writes use helper macros inconsistently (`lvds_set(lvds, phy->ofs.PLLTESTCR, ...)` looks easy to misuse because other accesses add `phy->base`); mode determination relies on the connector mode list’s first entry.
- Study notes: single-link primary, single-link secondary, and dual-link are all represented explicitly. Pixel clock math is based on LVDS “7 bits per lane per pixel clock sample”, hence repeated `*7` / `/7` conversions.
