# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxtu102.c

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxtu102.c`
- Purpose: provides the TU102/Turing-specific GR context-generation hooks by filling a `gf100_grctx_func` vtable.
- Important symbols/config: `tu102_grctx_generate_r419c0c()` tweaks live GR registers; `tu102_grctx_generate_sm_id()` programs SM IDs through `TPC_UNIT(..., 0x608/0x088)` after `gv100_gr_nonpes_aware_tpc()` remapping; `tu102_grctx_generate_unknown()` patches channel context at `0x408070`, `0x408074`, `0x419034`, and `0x408078`; `tu102_grctx_pack_sw_bundle64_init` carries one 64-bit bundle init pack.
- Dependencies: `ctxgf100.h` and a large inherited helper stack (`gf100_grctx_generate_main`, `gv100_grctx_generate_unkn`, `gm107_grctx_generate_bundle`, `gp100/gr102/gv100/gm200` helpers).
- Integration role: `tu102_grctx` selects buffer sizes (`bundle_size`, `pagepool_size`, `unknown_size`, `attrib_nr`, `alpha_nr`, `gfxp_nr`) and function pointers used by the generic GF100+ context framework for TU102.
- Risks and study notes: the `size >> 8` write in `tu102_grctx_generate_unknown()` is explicitly marked as a guess, and the file assumes inherited helpers are correct for most behavior; the useful comparison is against nearby `gf100_grctx_func` tables to see what TU102 overrides versus what it reuses.
