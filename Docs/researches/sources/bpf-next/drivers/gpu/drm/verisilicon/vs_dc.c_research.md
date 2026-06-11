# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc.c`
- Purpose: platform-driver entry point for the Verisilicon display controller core; owns MMIO, clocks, resets, IRQ, chip identity, and DRM initialization.
- Important symbols: `vs_dc_regmap_cfg`, `vs_dc_irq_handler()`, `vs_dc_probe()`, `vs_dc_remove()`, `vs_dc_shutdown()`, and `module_platform_driver`.
- Dependencies/integration: uses OF graph port count to size outputs, initializes regmap over MMIO, fills `vs_chip_identity` via `vs_fill_chip_identity()`, obtains `pix%u` clocks, then delegates DRM setup to `vs_drm_initialize()`.
- Risks/study notes: probe loops over `identity.display_count` when fetching pixel clocks, not `port_count`; if hardware exposes more displays than DT uses, missing clocks could still fail probe. IRQ path trusts `VSDC_TOP_IRQ_ACK` as readable pending bits and forwards raw mask to DRM code.
