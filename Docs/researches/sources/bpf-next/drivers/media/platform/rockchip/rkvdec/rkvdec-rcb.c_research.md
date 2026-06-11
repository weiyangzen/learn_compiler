# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.c`
- Purpose: manages per-context RCB (Rows/Cols Buffer) scratch allocations for Rockchip decoders, including sizing, allocation, address/size lookup, and teardown.
- Important symbols: `struct rkvdec_rcb_config` owns an array of `struct rkvdec_aux_buf`; `rkvdec_rcb_size()` computes each buffer from `rcb_size_info.multiplier` and width/height axis; public accessors are `rkvdec_rcb_buf_dma_addr()`, `rkvdec_rcb_buf_size()`, `rkvdec_rcb_buf_count()`.
- Dependencies/integration: used from `rkvdec_start_streaming()`/`rkvdec_stop_streaming()` in `rkvdec.c`; prefers SRAM via `gen_pool_dma_zalloc_align()`, optionally IOMMU-maps SRAM virtual addresses, and falls back to `dma_alloc_coherent()`.
- Risks/study notes: ID accessors do no bounds checking; size alignment changes when an IOMMU is present; cleanup logic depends on `cfg->rcb_count` only counting fully initialized buffers, which is why `cfg->rcb_count += 1` happens after per-buffer success.
