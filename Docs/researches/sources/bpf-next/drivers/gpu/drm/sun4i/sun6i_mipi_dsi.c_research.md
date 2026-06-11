# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.c`
Purpose: full MIPI DSI host/encoder/connector driver for A31/A64/A100-style hardware, including packet ECC/CRC helpers, instruction-engine programming, video timing/blanking packet construction, D-PHY bring-up, and limited DCS read/write transfer support. Key areas are `sun6i_dsi_encoder_enable()/disable()`, `sun6i_dsi_setup_*()` helpers, `sun6i_dsi_start()`, and the `mipi_dsi_host_ops` transfer path.
Dependencies/integration: integrates with TCON CPU-interface mode, Linux PHY and regulator frameworks, DRM panel discovery, and the MIPI DSI host framework. Risks/study notes: the file documents a known sequencing compromise where panel enable happens before HS entry because DCS commands fail later; transfer support is narrow (notably only 1-byte reads in the visible code), and much of the timing math is hardware-specific and only lightly justified.
