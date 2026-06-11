# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi_regs.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi_regs.h`
- Purpose: register map for the RZ/G2L/RZ/V2H MIPI DSI controller, covering PHY, PLL, link, video channel, and sequence-descriptor command engine registers.
- Important symbols: PHY control/timing registers (`DSIDPHYCTRL0`, `DSIDPHYTIM*`), RZ/V2H PLL/timing registers (`PLLENR`, `PLLCLKSET*`, `PHYT*`), video channel registers (`VICH1*`), and descriptor engine registers (`SQCH0DSC0*`, `RXRSS0R`).
- Dependencies/configuration: macros rely on generic `BIT`/`GENMASK`; several fields are family-specific but share one header through per-device register offsets.
- Integration role: low-level programming interface for both PHY bring-up and descriptor-based DSI command/video operations in `rzg2l_mipi_dsi.c`.
- Risks: a single header spans two hardware register layouts, so correct use depends on `phy_reg_offset` and `link_reg_offset` from match data.
- Study notes: sequence-channel descriptor registers are the distinctive part versus the older R-Car DSI block.
