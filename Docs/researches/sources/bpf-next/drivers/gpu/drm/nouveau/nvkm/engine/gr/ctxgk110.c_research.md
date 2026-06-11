# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110.c`
- Purpose: GK110 adapts GK104-style context generation with new FE/PRI/CWD/PD/BE/TPC/PPC defaults and a few extra live-register hooks.
- Important symbols: `gk110_grctx_init_icmd_0` and `gk110_grctx_init_a197_0` are the major table payloads; `gk110_grctx_generate_r419eb0()` sets bit `0x1000` in `0x419eb0`; `gk110_grctx_generate_r419f78()` clears bit 3 of `0x419f78`; `gk110_grctx` bumps `bundle_token_limit` to `0x7c0`.
- Dependencies: Reuses `gk104` bundle/pagepool/LTC/alpha-beta/GPC-TPC helpers, `gf117` attribute and ROP mapping helpers, and a mix of `gf119`, `gk104`, and local init blocks.
- Integration role: Main GK110 family binding. It preserves the GK104 execution model but swaps in GK110 register defaults and extra post-init register pokes.
- Risks and study notes: The init tables are dense and opaque; the differentiators are the extra hooks and the changed constants in PD/SM state. Later `gk110b` depends on many of these tables unchanged.
