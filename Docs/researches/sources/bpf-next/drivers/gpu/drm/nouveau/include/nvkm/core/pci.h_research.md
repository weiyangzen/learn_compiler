# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/pci.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/pci.h`
PCI-flavored `nvkm_device` wrapper. `struct nvkm_device_pci` adds `pci_dev` and suspend state, and `nvkm_device_pci_new()` constructs it. Integration role is one of the platform frontends selected through `nvkm_device_func`; no low-level behavior is shown here.
