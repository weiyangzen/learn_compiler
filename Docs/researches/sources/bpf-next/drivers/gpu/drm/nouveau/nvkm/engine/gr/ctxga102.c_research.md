# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxga102.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxga102.c`
GA102 GR context-generation overrides. It customizes SM-ID programming (`ga102_grctx_generate_sm_id()`), sets a few extra registers in `ga102_grctx_generate_unkn()` and `ga102_grctx_generate_r419ea8()`, and composes a `ga102_grctx` vtable from earlier generators (`gf100`, `gm107`, `gp100`, `gv100`, `tu102`, `gm200`). Integration role: latest visible GR context recipe in this subset, selected through per-chip GR code rather than directly by FIFO. Study note: this file is mostly a composition table; the important thing is which inherited generators it chooses.
