# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi.c`
- Purpose: MIPI DSI host and DRM bridge driver for RZ/G2L/RZ/V2H-family hardware, including two distinct PHY/clocking implementations, runtime PM, video-mode streaming, and memory-backed DCS packet transport.
- Important symbols: `struct rzg2l_mipi_dsi_hw_info` abstracts hardware families; `rzg2l_mipi_dsi_dphy_init()` handles the simpler PHY, while `rzv2h_mipi_dsi_dphy_init()` and related timing-table helpers support RZ/V2H; `rzg2l_mipi_dsi_host_transfer()` builds descriptor-based TX/RX operations using a coherent external buffer.
- Dependencies/configuration: depends on DRM bridge/MIPI DSI host frameworks, runtime PM, reset/clock APIs, DMA coherent memory, Renesas clock namespace helpers (`rzg2l_cpg_dsi_div_set_divider`, `rzv2h_get_pll_*`), and DT downstream bridge discovery.
- Integration role: unlike the older R-Car DSI driver, this one owns both bridge sequencing and a richer command transport path, and reports a required clock-divider ratio back to the Renesas CPG.
- Risks: hardware behavior is highly timing-sensitive; probe temporarily initializes the PHY with a fake 80 Mbps timing just to read `TXSETR`, and descriptor-based packet transport assumes the coherent DCS buffer is always available and large enough.
- Study notes: mentally split the file into common bridge/host flow and two PHY backends; the RZ/V2H path is much more table- and PLL-driven than the base RZ/G2L path.
