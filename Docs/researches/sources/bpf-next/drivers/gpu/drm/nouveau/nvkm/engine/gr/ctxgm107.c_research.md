# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm107.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm107.c`
- Purpose: First Maxwell-style full implementation. It changes both the static register tables and the runtime memory layout for bundles, pagepool, attrib CB, and per-PPC attribute state.
- Important symbols: `gm107_grctx_generate_bundle()` writes bundle state directly to `0x408004/08` and `0x418e24/28`; `gm107_grctx_generate_pagepool()` sets `0x418e30`; `gm107_grctx_generate_attrib()` uses a PPC-oriented layout with extra per-PPC bookkeeping in `0x418ea0 + n*4`; `gm107_grctx_generate_attrib_cb()` additionally patches `0x419c2c`; `gm107_grctx_generate_sm_id()` programs SM IDs into three register spaces.
- Dependencies: Reuses visible pieces from `gk208`, `gk110`, `gk104`, and `gf117`, along with shared GF100 helpers/macros like `PPC_UNIT`, `TPC_UNIT`, and `gf100_grctx_patch_wr32`.
- Integration role: New baseline for later Maxwell/Pascal/Volta helper reuse. Many later files inherit its bundle/pagepool/attrib/SM-ID behavior.
- Risks and study notes: The sizing constants are much larger (`attrib_nr_max=0xff0`, `alpha_nr_max=0x1800`) and the offset math changes from earlier generations. This is a high-value file for understanding the modern attribute buffer layout.
