# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_muram.c

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_muram.c`
Internal memory allocator for FMan MURAM. It wraps a `gen_pool` over an ioremap’d MURAM region and provides offset-based allocation/free helpers used by FMan DMA CAM and FIFO setup.

Important symbols/configuration:
- `struct muram_info` stores `gen_pool`, virtual base, and physical base.
- Public entry points: `fman_muram_init()`, `fman_muram_offset_to_vbase()`, `fman_muram_alloc()`, `fman_muram_free_mem()`.
- Pool granularity is `ilog2(64)`, so allocations are managed at 64-byte units.

Dependencies/integration:
- `fman.c` uses this allocator for DMA CAM and BMI FIFO memory.
- Uses kernel `genalloc` plus `ioremap()`/`memset_io()` for mapped SRAM-like memory.

Risks / code notes:
- There is no visible destroy/deinit API to undo `ioremap()` or destroy the pool.
- `fman_muram_alloc()` returns an `unsigned long` offset but uses `-ENOMEM` as an error sentinel; callers must use `IS_ERR_VALUE()` rather than NULL checks.
- Whole-region zeroing happens in `fman_muram_init()` and each allocation is also zeroed, so consumers rely on zero-initialized MURAM state.

Study notes:
- The allocator works in offsets relative to `muram->vbase`, because hardware registers want offsets while software sometimes needs a directly mapped virtual address.
