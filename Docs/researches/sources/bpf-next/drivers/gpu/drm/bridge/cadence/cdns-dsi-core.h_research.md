# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-core.h

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-core.h`
- Purpose: shared Cadence DSI type definitions and platform hook contract.
- Important symbols/config: `struct cdns_dsi_output`, `struct cdns_dsi_cfg`, `struct cdns_dsi_input`, `struct cdns_dsi_platform_ops`, and top-level `struct cdns_dsi` containing MMIO, clocks/reset, PHY, FIFO depths, completion, and init-state flags.
- Dependencies/integration: exported to core and wrapper files; `CONFIG_DRM_CDNS_DSI_J721E` adds wrapper MMIO storage.
- Risks/study notes: state is split between DRM bridge state (`cdns_dsi_cfg`) and runtime object flags (`link_initialized`, `phy_initialized`), so callers must preserve both atomic and runtime sequencing.
