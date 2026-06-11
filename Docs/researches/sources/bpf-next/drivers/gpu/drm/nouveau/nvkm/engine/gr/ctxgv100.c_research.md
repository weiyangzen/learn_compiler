# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgv100.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgv100.c`
- Purpose: Volta-era runtime implementation with VEID-specific bundle init data, new ROP mapping logic, and non-PES-aware SM-ID programming.
- Important symbols: `gv100_grctx_pack_sw_veid_bundle_init` is a dedicated per-VEID init script with 64-way stride; `gv100_grctx_generate_attrib()` follows the GP102-style `gfxp` layout; `gv100_grctx_generate_attrib_cb()` moves CB control to `0x419e00/04`; `gv100_grctx_generate_rop_mapping()` generalizes tile packing to `ceil(gpc_nr * tpc_nr / 6)` registers and fills `0x41bfb0+`; `gv100_grctx_generate_sm_id()` remaps TPC via `gv100_gr_nonpes_aware_tpc()`.
- Dependencies: Reuses `gm107` bundle and attrib-CB base helper, `gp102_grctx_generate_attrib_cb_size`, `gm200` skip-table/R406500/R419A3C, `gp100_grctx_generate_pagepool` and SMID config, and `gk104_grctx_generate_gpc_tpc_nr`.
- Integration role: New high-end architecture base with extra control hooks `unkn88c` and `r400088` and a VEID bundle-init pack not present in earlier files.
- Risks and study notes: The tile/ROP mapping algorithm changes materially from GF117’s modulo scheme. The extra readbacks in `gv100_grctx_unkn88c()` suggest posted-write sensitivity on those registers.
