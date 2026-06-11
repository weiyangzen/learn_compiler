# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk104.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk104.c`
- Purpose: GK104 is a major step up in complexity. It defines extensive register packs and several new runtime hooks for bundle/pagepool programming, LTC patching, alpha/beta table generation, and topology reporting.
- Important symbols: `gk104_grctx_generate_patch_ltc()` snapshots `0x17e91c/0x17e920` into the context image; `gk104_grctx_generate_bundle()` extends the shared bundle setup by programming `0x4064c8`; `gk104_grctx_generate_pagepool()` sets `0x4064cc`; `gk104_grctx_generate_alpha_beta_tables()` builds per-distribution masks into `0x406800` / `0x406c00`; `gk104_grctx` increases bundle size to `0x3000` and alpha size to `0x648`.
- Dependencies: Reuses many visible blocks from `gf119`, `gf117`, and shared GF100 helpers. Includes `<subdev/fb.h>` and `<subdev/mc.h>` for lower-level device/MMIO interactions.
- Integration role: Base implementation for later GK110/GK208 and several post-Kepler descendants. Its runtime helpers become the common path for bundle, pagepool, topology, and alpha/beta distribution.
- Risks and study notes: `gk104_grctx_generate_r418800()` is explicitly disabled with `if (0)`, documenting unresolved hardware behavior. The alpha/beta table generator is the key algorithmic part and worth tracing carefully because it mixes per-GPC, per-PPC, and per-TPC masks.
