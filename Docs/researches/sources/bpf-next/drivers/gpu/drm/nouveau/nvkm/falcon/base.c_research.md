# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/base.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/base.c`
Central falcon utility layer. It abstracts DMA/PIO memory access, firmware load helpers (`load_imem`, `load_dmem`, `start`, `reset`), one-time falcon capability discovery (`version`, `secret`, port counts, limits), and exclusive acquisition via `nvkm_falcon_get/put`; integration touches MC/TOP/timer code, and the main risks are strict transfer alignment rules and concurrency around falcon ownership.
