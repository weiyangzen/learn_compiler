# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-pvi.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-pvi.c`
- Purpose: i.MX8MP HDMI Parallel Video Interface bridge block between LCDIF-style input and downstream HDMI bridge.
- Important symbols/config: `HTX_PVI_CTRL` bits for input/output sync/de polarity, mode select, and enable; atomic enable reads adjusted mode and negotiated/input bus flags to program polarity; input bus format query is delegated to next bridge.
- Dependencies/integration: DRM bridge atomic hooks, OF graph next-bridge discovery, runtime PM, direct MMIO.
- Risks/study notes: relies on either downstream `timings->input_bus_flags` or negotiated bridge-state flags, so missing timing metadata can affect DE polarity programming.
