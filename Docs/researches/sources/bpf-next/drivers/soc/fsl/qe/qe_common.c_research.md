# Research: sources/bpf-next/drivers/soc/fsl/qe/qe_common.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/qe_common.c`
- Common CPM/QE MURAM allocator: discovers the MURAM DT node, builds a gen_pool over its address ranges, maps it, and provides raw and devm-managed allocation/free helpers plus address/offset/DMA conversions.
- Important symbols are `muram_pool`, `muram_vbase`, `muram_pbase`, allocation helpers (`cpm_muram_alloc`, `cpm_muram_alloc_fixed`, `devm_*` variants), and conversion helpers (`cpm_muram_addr`, `cpm_muram_offset`, `cpm_muram_dma`). The allocator tracks active blocks in `muram_block_list`.
- Depends on OF address translation, genalloc, devres, and MMIO helpers. Integration role is shared on-chip RAM management for QE/CPM clients.
- Risks/study notes: bookkeeping is external to gen_pool and keyed by start offset, so corruption of `muram_block_list` would break frees. Zeroing is done immediately after allocation with `memset_io`, which is functional but can be costly for large regions.
