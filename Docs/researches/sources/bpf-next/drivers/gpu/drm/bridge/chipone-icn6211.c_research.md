# Research: sources/bpf-next/drivers/gpu/drm/bridge/chipone-icn6211.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/chipone-icn6211.c`
- Purpose: Chipone ICN6211 MIPI-DSI-to-RGB converter bridge supporting both native DSI probe and I2C-controlled configuration with a DSI-attached downstream device.
- Important symbols/config: dense 8-bit register map with regmap access tables; custom regmap bus for DSI generic read/write; `chipone_configure_pll()` searches PLL divisors/multipliers against either external `refclk` or DSI HS clock; atomic hooks program timings, polarity, PLL, power sequencing.
- Dependencies/integration: DRM bridge APIs, MIPI DSI host/device APIs, GPIO/regulators/clock, optional I2C control plane, OF graph to locate panel bridge and DSI host.
- Risks/study notes: `chipone_dsi_write()` ignores `count` and always writes 2 bytes, so it assumes regmap issues single-register writes only; power-on error handling is best-effort and does not unwind partially enabled rails; PLL search is integer-only and may leave non-trivial pixel-clock error.
