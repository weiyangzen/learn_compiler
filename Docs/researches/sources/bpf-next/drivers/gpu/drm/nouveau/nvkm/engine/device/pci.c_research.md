# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/pci.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/pci.c`
Purpose: PCI-backed `nvkm_device` bring-up, suspend/resume hooks, BAR lookup, IRQ exposure, DMA mask setup, and a very large static PCI/subsystem ID-to-name/quirk database for NVIDIA devices. Important symbols: `nvkm_device_pci_device`, `nvkm_device_pci_vendor`, per-device quirk tables like `nvkm_device_pci_10de_0189`, `nvkm_device_pci_func`, and `nvkm_device_pci_new()`. Dependencies/integration: uses Linux PCI/DMA APIs plus `nvkm_device_ctor()` from `priv.h`; `user.c` later maps BAR0 through these callbacks. Risks/study notes: BAR index logic assumes BAR ordering and 64-bit BAR packing; name/quirk resolution is table-driven and easy to regress by bad entries; `nvkm_device_ctor()` failure handling is worth tracing because allocation/device-enable cleanup is split across ctor/dtor paths.
