# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/Kbuild

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/Kbuild`
- Purpose: build manifest for PCI/AGP/PCIe support across GPU generations.
- Important symbols: object list from `agp.o` through `gh100.o`.
- Dependencies: Kbuild only.
- Integration role: links common PCI core plus per-generation backends.
- Risks: backend selection is elsewhere; this just ensures all implementations are compiled.
