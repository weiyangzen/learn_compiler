# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_drv.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_drv.c`
Purpose: generic mgag200 PCI/DRM entrypoint and shared device bring-up. Important symbols: module param `mgag200_modeset`, low-level helpers `mgag200_init_pci_options()`, `mgag200_probe_vram()`, `mgag200_device_preinit()`, `mgag200_device_init()`, the `drm_driver`, PCI ID table, and `mgag200_pci_probe()/remove()/shutdown()`. Dependencies/integration: dispatches to per-chip `*_device_create()` factories, sets up MMIO/VRAM mappings, registers DRM, and starts fbdev emulation via `drm_client_setup_with_fourcc()`. Risks/study notes: VRAM probing writes test patterns into mapped memory; some variants program PCI option registers before shared init while others do not; BAR assumptions are fixed (BAR1 MMIO, BAR0 VRAM).
