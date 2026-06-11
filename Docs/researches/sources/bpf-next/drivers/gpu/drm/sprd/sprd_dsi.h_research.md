# Research: sources/bpf-next/drivers/gpu/drm/sprd/sprd_dsi.h

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dsi.h`
Purpose: internal DSI/PHY ABI. It defines work/burst/color enums, PLL timing enums, `dphy_pll`, `dsi_context`, `sprd_dsi`, the `encoder_to_dsi()` helper, and exported PLL/timing function prototypes; integration role is the private contract between `sprd_dsi.c`, `megacores_pll.c`, and the rest of the Sprd stack. Study note: `dsi_context` mixes static policy flags and live hardware state, so it should be read alongside the enable/init paths.
