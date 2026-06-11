# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_dsi.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_dsi.c`
Purpose: MIPI DSI host/controller and D-PHY programming for KeemBay’s display output path. Key symbols: static singleton host/device/bridge globals; frame/DSI default config structs; packet/timing helpers like `mipi_get_datatype_params()`, `mipi_tx_fg_section_cfg()`, `mipi_tx_fg_cfg_regs()`, `mipi_tx_init_cntrl()`; PLL/D-PHY setup in `mipi_tx_pll_setup()` and `mipi_tx_init_dphy()`; and bridge/encoder/MMIO/clock init helpers. Dependencies: MIPI DSI core, DRM bridge/connector APIs, syscon routing registers, and raw MIPI register definitions from `kmb_regs.h`. Integration role: registers a very thin DSI host, configures controller timings from `drm_display_mode`, initializes PHY lanes/rates/PLL, then connects LCD output to an external ADV7535 bridge. Risks/study notes: host ops are stubs (`transfer/attach/detach` mostly no-op), global singleton state means only one host/device instance is expected, several functions ignore error returns from deep init steps, and many magic values come straight from databook/Myriadx tests.
