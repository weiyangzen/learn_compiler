# Research: sources/bpf-next/drivers/gpu/drm/bridge/nwl-dsi.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/nwl-dsi.c`
- Purpose: Northwest Logic MIPI DSI host/bridge driver for i.MX8, integrating a DRM bridge on the output side and a `mipi_dsi_host` for command/video transport.
- Important symbols/config: `struct nwl_dsi` holds bridge, DSI host, PHY, clocks, mux, four reset controls, transfer state, and SoC quirk flags. Transfer handling uses `struct nwl_dsi_transfer` with completion-based IRQ completion.
- Core flow: probe parses clocks/PHY/resets/mux/MMIO/IRQ, registers the DSI host, selects LCDIF or DCSS input via graph/mux, and adds the DRM bridge. `mode_set()` computes D-PHY timings, resumes power, enables clocks, deasserts resets in the required order, configures host and DPI blocks, and powers the PHY. Atomic enable finally deasserts DPI reset. DSI command transfers run through `nwl_dsi_host_transfer()` plus IRQ-driven completion.
- Dependencies/integration: MMIO regmap, MIPI DSI host APIs, PHY MIPI-DPHY configuration helpers, runtime PM, input mux control, DRM atomic bridge state, and SoC revision matching for errata quirk `E11418_HS_MODE_QUIRK`.
- Risks: reset sequencing is delicate and explicitly documented as partly out-of-order versus ideal panel configuration flow; error handling uses a latched `dsi->error` side channel, which is compact but easy to misuse; transfer direction detection relies on message type checks.
- Study notes: this is the most host-controller-like file in the set. The helper trio `ps2bc()`, `ui2bc()`, `us2lp()` and the reset-order comments are key to understanding timing and bring-up.
