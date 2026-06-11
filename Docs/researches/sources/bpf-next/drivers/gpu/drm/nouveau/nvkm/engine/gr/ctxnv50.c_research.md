# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv50.c

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv50.c`
- Purpose: builds NV50-family PGRAPH context-switch microcode (`ctxprog`) and default per-channel context images (`ctxvals`/`grctx`) for save/load on GPU.
- Important symbols/config: `CP_FLAG_*` and `CP_*` define the ctxprog ISA/flag protocol; `nv50_grctx_generate()` emits the control-flow skeleton; `nv50_gr_construct_mmio()`, `nv50_gr_construct_xfer1()`, and `nv50_gr_construct_xfer2()` populate MMIO and xfer state; `dd_emit()` and `xf_emit()` advance `ctx->ctxvals_pos` and optionally write defaults.
- Dependencies: `ctxnv40.h`/`nv50.h` macros such as `cp_set`, `cp_bra`, `cp_ctx`, `gr_def`; `nvkm_rd32/wr32/wo32`; framebuffer RAM type via `device->fb->ram->type`; chipset gates through `device->chipset`, `IS_NVA3F`, and `IS_NVAAF`.
- Integration role: `nv50_grctx_init()` uploads generated ctxprog to GR registers `0x400324/0x400328`, returns required ctxvals size, and `nv50_grctx_fill()` materializes the per-channel memory image used by context switching.
- Risks and study notes: the file is heavily magic-number-driven, includes comments about unknown/fixup behavior (“needed”, “guess”, “no idea why”), and uses many chipset-specific branches plus unit masks from `0x1540`; incorrect defaults or strand sizing can cause lockups, flicker, or broken 3D/CUDA, so the key study path is understanding `NVKM_GRCTX_PROG` vs `NVKM_GRCTX_VALS`, strand/gene layout, alignment/padding, and where each emitted block lands in ctx memory.
