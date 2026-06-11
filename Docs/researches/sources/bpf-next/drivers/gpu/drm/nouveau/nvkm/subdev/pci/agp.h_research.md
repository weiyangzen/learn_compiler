# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.h

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.h`
- Purpose: AGP interface header with compile-time stubs.
- Important symbols: declarations under `__NVKM_PCI_AGP_H__`; stub inlines return `-ENOSYS` or no-op when AGP is unavailable.
- Dependencies: `priv.h`, kernel config macros.
- Integration role: lets PCI core call AGP hooks unconditionally.
- Risks: behavior changes drastically with config, so callers must tolerate no-op AGP paths.
