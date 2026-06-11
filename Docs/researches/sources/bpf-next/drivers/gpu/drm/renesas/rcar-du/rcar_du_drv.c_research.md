# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.c`
- Purpose: top-level R-Car DU platform/DRM driver, including SoC capability tables, OF matching, probe/remove/shutdown, DMA mask selection, and PM suspend/resume.
- Important symbols/configuration: many `rcar_du_device_info` instances describe generation, feature bits, route topology, encoder counts, RPF count, and clock-routing masks per SoC; `rcar_du_probe()` allocates the DRM device, maps MMIO, sets DMA mask, initializes modeset, and registers the DRM device.
- Dependencies/integration: feeds `rcar_du_modeset_init()` with `device_info`; ties into DRM core (`drm_dev_register`, fbdev client setup) and Linux PM/device tree.
- Risks: platform behavior is data-driven by large static tables, so route/feature mistakes would surface as wrong runtime topology; DMA mask depends on VSP presence, which materially changes acceptable buffer addressing.
- Study notes: the static SoC tables are the core “configuration database” for the whole Renesas subset.
