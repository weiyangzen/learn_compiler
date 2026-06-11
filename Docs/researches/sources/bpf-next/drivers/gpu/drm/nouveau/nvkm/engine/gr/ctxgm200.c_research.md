# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm200.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm200.c`
- Purpose: Hook-only GM200 layer that adjusts Maxwell-generation runtime programming without redefining table packs.
- Important symbols: `gm200_grctx_generate_smid_config()` emits packed SM-to-(GPC,TPC) mappings into `0x405b60` and `0x405ba0`; `gm200_grctx_generate_tpc_mask()` writes the GPC/TPC presence mask to `0x4041c4`; `gm200_grctx_generate_dist_skip_table()` computes per-GPC PPC skip masks rather than zeroing them; `gm200_grctx_generate_r418e94()` and `gm200_grctx_generate_r419a3c()` program additional live registers.
- Dependencies: Builds entirely on `gk104_grctx_generate_unkn`, `gm107_grctx_generate_bundle/pagepool/attrib/attrib_cb/sm_id`, and `gf117_grctx_generate_rop_mapping`.
- Integration role: Supplies the common runtime deltas used by Pascal and Volta descendants.
- Risks and study notes: The interesting part is the topology math around `ppc_tpc_min`, `ppc_tpc_nr`, and `ppc_tpc_mask`. There is no local table data, so bugs here affect every later user of these helper hooks.
