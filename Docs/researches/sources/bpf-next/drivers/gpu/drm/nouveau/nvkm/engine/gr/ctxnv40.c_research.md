# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.c`
- Purpose: Legacy NV40 context-program generator. Instead of `gf100_grctx_func` packs, it emits a small microcode program plus a context-value image for save/restore.
- Important symbols: `nv40_gr_vs_count()` derives vertex-shader count from `chipset`; `nv40_gr_construct_general()`, `*_state3d()`, and `nv40_gr_construct_shader()` emit register blocks and defaults; `nv40_grctx_generate()` builds the control-flow program using labels like `cp_setup_load`, `cp_swap_state`, and `cp_exit`; `nv40_grctx_fill()` materializes values into a GPU object; `nv40_grctx_init()` uploads the generated microcode to `0x400328`.
- Dependencies: Uses opcode/flag helpers from `ctxnv40.h`, chipset tests from `nv40.h`, `nvkm_wr32` / `nvkm_wo32`, and kernel allocation (`kmalloc`, `kfree`).
- Integration role: Separate older implementation path for NV40-class hardware, predating the later table-driven GF100+ structure.
- Risks and study notes: The file openly documents uncertainty relative to NVIDIA’s original context programs. Hardcoded offsets, large chipset-specific branches, and manual microcode generation make it fragile but also self-contained.
