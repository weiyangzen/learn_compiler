# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dpsub.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dpsub.h`
- Purpose: central subsystem type declarations and audio stubs.
- Important symbols: `enum zynqmp_dpsub_port`, `enum zynqmp_dpsub_format`, and `struct zynqmp_dpsub` containing clocks, connectivity, bridge, display, layers, DP, DMA alignment, and audio.
- Dependencies: `linux/types.h`.
- Integration role: shared state passed through all Xilinx DP subsystem source files.
- Risks: many cross-module invariants live in this struct, especially `dma_enabled`, `connected_ports`, and ownership of `drm`.
- Study notes: `CONFIG_DRM_ZYNQMP_DPSUB_AUDIO` controls whether real audio init/uninit functions exist or inline no-ops are used.
