# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp100.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp100.c`
- Purpose: Pascal base runtime hooks. It changes pagepool placement, attrib layout, attrib-CB sizing, and SM-ID distribution packing.
- Important symbols: `gp100_grctx_generate_pagepool()` patches `0x40800c/10` and `0x419004/08`; `gp100_grctx_generate_attrib()` uses separate alpha and attrib registers (`0x40585c`, `0x405830`) and allocates per-PPC attrib storage using `ppc_tpc_max`; `gp100_grctx_generate_attrib_cb_size()` computes a 128-byte-aligned CB size from total alpha storage plus per-PPC attrib blocks; `gp100_grctx_generate_smid_config()` changes the GPC mapping layout to groups of four TPCs.
- Dependencies: Reuses `gm107_grctx_generate_bundle`, `gm107_grctx_generate_attrib_cb`, `gm107_grctx_generate_sm_id`, `gm200` skip-table/TPC-mask/R406500/R419A3C helpers, and `gk104_grctx_generate_gpc_tpc_nr`.
- Integration role: Core Pascal runtime base reused directly by GP102/GP104/GP107.
- Risks and study notes: The switch from per-active-PPC sizing to `ppc_tpc_max` sizing is the key semantic change. The CB sizing helper is also critical because later Pascal parts reuse it unchanged.
