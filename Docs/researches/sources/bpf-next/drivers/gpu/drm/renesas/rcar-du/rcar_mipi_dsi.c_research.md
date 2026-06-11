# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.c`
- Purpose: DRM bridge plus MIPI DSI host driver for R-Car DSI TX blocks, handling PLL/PHY programming, video-mode startup, HS clocking, and short command transfers.
- Important symbols: `struct rcar_mipi_dsi_device_info` parameterizes V3U vs V4H hardware; `rcar_mipi_dsi_parameters_calc()` and `rcar_mipi_dsi_pll_calc()` derive PLL settings; `rcar_mipi_dsi_startup()` sequences PHY/PLL/video clocks; host ops implement register-based command TX/RX limited to 16-byte payloads.
- Dependencies/configuration: depends on DRM bridge and MIPI DSI host frameworks, DSI register macros, clock/reset APIs, `read_poll_timeout`, and downstream bridges/panels discovered from DT.
- Integration role: combines link bring-up for video streaming with command-mode transactions needed by attached DSI peripherals.
- Risks: command mode is deliberately limited to 16-byte payloads and uses polling only; PLL search may leave `setup_info` underpopulated if no valid config exists, and several error paths only log generic failures.
- Study notes: the file splits cleanly into PHY test-write tables, PLL math, video startup/shutdown, then DSI host command transport; V3U/V4H differences are mostly data-driven.
