# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf110.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf110.c`
- Purpose: GF110 variant of the GF100-family context generator, mostly reusing GF108/GF100 data with a few method/setup differences.
- Important symbols: `gf110_grctx_init_icmd_0` is another large internal-command table; `gf110_grctx_init_9197_0` and `gf110_grctx_init_9297_0` provide additional method-class state; `gf110_grctx_init_setup_0` changes setup defaults such as `0x418830` and `0x4188fc`; `gf110_grctx` is the exported dispatch table.
- Dependencies: Reuses `gf108_grctx_init_9097_0`, shared `gf100_grctx_init_902d_0` / `9039_0` / `90c0_0`, and shared GF100 generators for main, unknown setup, bundle, pagepool, attrib, SM IDs, TPC numbering, ROP mapping, and alpha/beta tables.
- Integration role: Thin specialization layer for GF110. Relative to GF108 it swaps in different method packs and a different GPC setup pack while leaning more heavily on shared GF100 runtime helpers.
- Risks and study notes: This file is highly copy-driven; drift against nearby GF108/GF119 variants is the main maintenance hazard. One visible oddity is that `gf110_grctx` does not explicitly initialize `alpha_nr` / `alpha_nr_max` the way adjacent chipsets do, so that initializer is worth cross-checking against `struct gf100_grctx_func` layout and defaults.
