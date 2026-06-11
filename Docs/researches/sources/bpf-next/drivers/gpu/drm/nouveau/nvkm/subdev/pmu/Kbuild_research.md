# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/Kbuild

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/Kbuild`
- Purpose: build manifest for PMU support and embedded firmware-backed backends.
- Important symbols: object list from `base.o` through `gp10b.o`.
- Dependencies: Kbuild only.
- Integration role: links generic PMU core, chip backends, and memx support.
- Risks: firmware header compilation is indirect via C sources, not listed here.
