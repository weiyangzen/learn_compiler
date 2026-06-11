# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp102.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp102.c`
- Purpose: GP102 extends GP100 with a distinct `gfxp` region and one extra BE register hook.
- Important symbols: `gp102_grctx_generate_attrib()` introduces `gfxp_nr` and uses it for the `o + 0xc0` allocation size while writing regular attrib size through a GPC register (`0xc44 + ppc*4`); `gp102_grctx_generate_attrib_cb_size()` sizes the CB from alpha plus `gfxp_nr * ppc_nr * ppc_tpc_max`; `gp102_grctx_generate_r408840()` clears low bits in `0x408840`.
- Dependencies: Reuses `gp100_grctx_generate_pagepool`, `gp100_grctx_generate_attrib_cb`, `gp100_grctx_generate_smid_config`, plus GM107/GM200/GK104/GF117 helpers.
- Integration role: First visible Pascal variant where graphics-private (`gfxp`) storage is explicit in the vtable and allocation logic.
- Risks and study notes: The distinction between `attrib_nr` bookkeeping and `gfxp_nr` storage is easy to miss. Reviewers should track `bs`, `gs`, and the two register targets (`o + 0xc0` vs `GPC_UNIT(...0xc44...)`) separately.
