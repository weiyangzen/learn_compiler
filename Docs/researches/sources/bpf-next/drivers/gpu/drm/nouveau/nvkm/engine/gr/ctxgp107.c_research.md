# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp107.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp107.c`
- Purpose: GP107 is another constant-only Pascal derivative, but with different capacity numbers.
- Important symbols: `gp107_grctx` lowers `bundle_token_limit` to `0x300` and changes sizing aggressively: `attrib_nr_max=0x15de`, `attrib_nr=0x540`, `gfxp_nr=0xe94`.
- Dependencies: Same helper mix as GP104: `gm107` bundle/attrib-CB/SM-ID, `gp100` pagepool/SMID config, `gp102` attrib sizing/placement, `gm200` topology helpers, `gf117` ROP mapping.
- Integration role: Tuning-only wrapper for a smaller Pascal derivative.
- Risks and study notes: The file’s whole meaning is in its numbers. Those constants are opaque and should be compared against hardware limits or traces before any refactor.
