# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/Kbuild

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/Kbuild`
Build manifest for the SEC2 engine family. It always compiles `base.o` plus generation-specific backends (`gp102`, `gp108`, `tu102`, `ga102`) and the GSP/R535 fallback backend; study it to see the supported SEC2 generations in this subset.
