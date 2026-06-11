# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110b.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110b.c`
- Purpose: Minimal GK110B specialization.
- Important symbols: `gk110b_grctx_init_sm_0` replaces only the SM register defaults; `gk110b_grctx_pack_tpc` swaps that SM block into the otherwise GK110 TPC sequence; `gk110b_grctx` lowers `bundle_token_limit` to `0x600`.
- Dependencies: Entirely built from `gk110`, `gk104`, `gf117`, and shared GF100 helpers.
- Integration role: Thin derivative that says “use GK110 everywhere except SM init and one token-limit constant.”
- Risks and study notes: Since the file is so small, correctness hinges on inherited behavior. Any change in shared GK110 packs or GK104 runtime helpers will directly affect GK110B.
