# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf117.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf117.c`
- Purpose: GF117 introduces a more PPC-aware layout. The file defines hub/GPC/TPC/PPC register packs and custom runtime logic for distribution, ROP/tile mapping, and attribute placement.
- Important symbols: `gf117_grctx_generate_dist_skip_table()` zeros the `0x4064d0` skip-table block; `gf117_grctx_generate_rop_mapping()` packs `gr->tile[]` into three register domains (`0x418b*`, `0x41bf*`, `0x4078*`); `gf117_grctx_generate_attrib()` allocates alpha/beta storage per PPC using `ppc_tpc_nr[][]` and `ppc_mask[]`; `gf117_grctx` selects larger alpha sizing (`0x7ff` / `0x324`).
- Dependencies: Reuses visible blocks from `gf119` (`fe`, `be`, `prop`, `gpc_unk_1`, `crstr`, `sm`), `gf108_grctx_init_gpm_0`, and shared GF100/GK104 helpers/macros such as `PPC_UNIT`, `gf100_grctx_patch_wr32`, `nvkm_wr32`, and `gk104_grctx_generate_unkn`.
- Integration role: This is the first visible file where PPC topology materially changes context programming, and later Kepler/Maxwell/Pascal code reuses its PPC-oriented attribute and ROP-mapping routines.
- Risks and study notes: The modulo/shift math in `gf117_grctx_generate_rop_mapping()` and the PPC loop in `gf117_grctx_generate_attrib()` are the real logic. They depend on accurate `tpc_total`, `screen_tile_row_offset`, `ppc_mask`, and per-PPC TPC counts.
