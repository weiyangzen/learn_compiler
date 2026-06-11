# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.c`
- Purpose: full DRM bridge driver for R-Car LVDS encoders across multiple SoC generations, including PLL setup, mode selection, DT parsing, dual-link coordination, and runtime PM.
- Important symbols: `struct rcar_lvds_device_info` encodes generation/quirks/PLL handler; quirk bits such as `RCAR_LVDS_QUIRK_EXT_PLL` and `RCAR_LVDS_QUIRK_DUAL_LINK` drive large control-flow differences; `rcar_lvds_enable()/disable()` program sequencing; `rcar_lvds_pclk_enable()/disable()` expose extended-PLL control to the DU.
- Dependencies/configuration: uses DRM bridge/panel/of helpers, clocks, resets, runtime PM, `rcar_lvds_regs.h`, and DT bindings including optional `renesas,companion` for dual-link.
- Integration role: sits downstream of the DU encoder path and can also act as a clock provider-like component for DU dot-clock generation on D3/E3-class parts.
- Risks: enable/disable ordering is hardware-sensitive, especially for Gen3 quirks and dual-link companion recursion; DT companion handling mutates another bridge’s private state, explicitly called out as a FIXME.
- Study notes: read this in three layers: PLL math, bridge enable/disable sequencing, then DT/SoC quirk resolution; the D3/E3 PLL search code is the most algorithmic part.
