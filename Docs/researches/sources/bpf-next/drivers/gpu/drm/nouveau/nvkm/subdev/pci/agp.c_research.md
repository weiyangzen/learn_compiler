# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.c`
- Purpose: AGP support layer including bridge quirks, preinit reset sequence, mode selection, and MTRR write-combine setup.
- Important symbols: `nvkm_device_agp_quirks[]`; `nvkm_agp_ctor()` reads bridge info and applies `NvAGP`; `nvkm_agp_preinit()` disables AGP/fast writes and resets blocks; `nvkm_agp_init()/fini()/dtor()` manage bridge acquisition and MTRR lifetime.
- Dependencies: Linux AGP backend APIs, config options, PCI IDs, low-level PCI register access via `nvkm_pci_*`.
- Integration role: optional transport setup used by `pci/base.c` when `device->type == NVKM_DEVICE_AGP`.
- Risks: lots of hardware-sequencing assumptions; mode coercion and fast-write disabling are heuristic; compiled out entirely when AGP support is absent.
