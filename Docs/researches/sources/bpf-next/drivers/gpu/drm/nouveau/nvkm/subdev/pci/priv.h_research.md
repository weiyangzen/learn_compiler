# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/priv.h

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/priv.h`
- Purpose: PCI private interface and backend vtable.
- Important symbols: `struct nvkm_pci_func` with config, init, MSI, and nested PCIe hooks; helper declarations for shared generation-specific routines.
- Dependencies: public `subdev/pci.h`.
- Integration role: contract between generic PCI core and per-generation backends.
- Risks: several helpers return non-enum ints for speed/version semantics, so callers need backend-specific interpretation.
