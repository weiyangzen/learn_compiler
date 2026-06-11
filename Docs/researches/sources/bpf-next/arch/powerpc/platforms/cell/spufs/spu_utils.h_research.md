# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_utils.h

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_utils.h`
- Purpose: shared SPU-side helper definitions for save/restore microcode.
- Important symbols: `addr64`, `spu_reg128v`, `struct dma_list_elem`, global `dma_list[15]`, `regs_spill` extern, offset macros `LSCSA_BYTE_OFFSET` / `LSCSA_QW_OFFSET`, and helper routines for event/tag mask setup and DMA list / PUTLLC / tag status flows.
- Dependencies/config: compiled under SPU toolchain with SPU intrinsics and `struct spu_lscsa`.
- Integration role: common firmware utility layer used by both `spu_save.c` and `spu_restore.c`.
- Risks: uses a dummy null pointer struct for offset calculation, which is conventional but layout-sensitive; DMA list size/count assumes the 240KB upper-LS transfer scheme.
- Study notes: this header captures the shared “protocol vocabulary” for SPU context switching.
