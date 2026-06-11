# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/Kconfig

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/Kconfig`
- Purpose: build-time configuration for Cadence bridge drivers in this subtree.
- Important symbols/configuration: `DRM_CDNS_DSI`, `DRM_CDNS_DSI_J721E`, `DRM_CDNS_MHDP8546`, and `DRM_CDNS_MHDP8546_J721E`.
- Dependencies: all entries depend on `OF`; DSI selects MIPI DSI, panel bridge, PHY, and videomode helpers; MHDP selects DP/HDCP/display helpers and panel bridge.
- Integration role: gates compilation of the Cadence DSI and DP bridge cores and their TI J721E wrapper code.
- Risks: wrappers default to `y` once the parent symbol is enabled, so enabling the core implicitly pulls platform wrapper code unless disabled.
- Study notes: this file is purely declarative but important for understanding which objects in the Makefile can appear together.
