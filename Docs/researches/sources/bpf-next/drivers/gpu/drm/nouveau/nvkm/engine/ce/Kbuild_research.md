# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/Kbuild

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/ce/Kbuild`
- Purpose: build manifest for copy-engine implementations across GPU generations.
- Important symbols/configuration: compiles CE engines for `gt215`, `gf100`, `gk104`, `gm107`, `gm200`, `gp100`, `gp102`, `gv100`, `tu102`, `ga100`, `ga102`, and `gb202`.
- Dependencies/integration: paired with device chipset tables in `engine/device/base.c`, which decide which constructor and instance bitmask are used at runtime.
- Risks/study notes: inclusion of a source here does not imply all kernels/devices use it; runtime constructor selection is data-driven elsewhere.
