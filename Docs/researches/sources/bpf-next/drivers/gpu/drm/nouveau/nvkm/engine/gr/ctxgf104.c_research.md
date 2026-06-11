# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf104.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf104.c`
GF104 GR context specialization. It overrides a few TPC-local init tables (`gf104_grctx_init_tex_0`, `*_l1c_0`, `*_sm_0`), builds a custom `gf104_grctx_pack_tpc`, and publishes `gf104_grctx` while reusing most GF100 generators. Integration role: example of how later GR generations alter only a subset of register packs while keeping the same FIFO-facing context model. Study note: useful contrast with `gf100_grctx` because it shows the intended granularity of per-chip overrides.
