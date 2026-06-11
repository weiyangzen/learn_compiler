# Research: sources/bpf-next/drivers/gpu/drm/mcde/mcde_drv.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_drv.c`
Core platform/DRM driver: probes power/clocks/MMIO/IRQ, validates hardware revision, populates child DSI devices, builds the component graph, sets up mode_config and simple display pipe, registers the DRM device, and handles shutdown/unbind. Key integration points are `mcde_probe()`, `mcde_modeset_init()`, and the component master ops; visible risks/study notes are the strict single supported PID (`0x03000800`), invasive regulator power-cycling, first-bridge-wins output selection, and reliance on component registration order for DSI child discovery.
