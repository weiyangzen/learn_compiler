# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf108.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf108.c`
- Purpose: GF108-specific GR context recipe. Most of the file is declarative register init data (`gf100_gr_init` arrays and `gf100_gr_pack` pack lists) plus a `gf100_grctx_func` vtable that selects GF108 sizing and hooks.
- Important symbols: `gf108_grctx_init_icmd_0` is the long internal-command register script; `gf108_grctx_init_9097_0` and `gf108_grctx_init_9197_0` are class/method state blocks; `gf108_grctx_generate_attrib()` allocates per-TPC beta/alpha regions using `TPC_UNIT(..., 0x500)` and patches `0x405830` / `0x4064c4`; `gf108_grctx_generate_unkn()` sets a fixed set of mask bits on live hardware.
- Dependencies: Pulls shared helpers and table fragments from `ctxgf100.h`, including `gf100_grctx_generate_*`, `gf100_grctx_init_*`, `gf104_grctx_init_*`, `TPC_UNIT`, `gf100_grctx_patch_wr32`, and `nvkm_mask`.
- Integration role: Serves as the chipset-specific binding layer for GF108, mixing local tables with shared GF100/GF104 blocks and exporting `gf108_grctx` for the rest of Nouveau GR setup.
- Risks and study notes: Almost all behavior is encoded as magic register/value tables, so review is mostly comparative. The interesting logic is the per-TPC attribute layout and the hardcoded “unknown” register masks; both are sensitive to topology (`gpc_nr`, `tpc_nr[]`, `tpc_total`) and easy to break if sizing constants change.
