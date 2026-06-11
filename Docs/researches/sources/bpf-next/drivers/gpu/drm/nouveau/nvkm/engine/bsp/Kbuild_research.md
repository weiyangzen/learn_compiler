# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/bsp/Kbuild

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/bsp/Kbuild`
- Purpose: build manifest for BSP engine support in this subset.
- Important symbols/configuration: adds only `nvkm/engine/bsp/g84.o`.
- Dependencies/integration: implies this subset exposes a single BSP implementation source, with chipset selection handled elsewhere.
- Risks/study notes: support breadth is determined outside this file; this fragment only says which object file is compiled, not which devices instantiate it.
