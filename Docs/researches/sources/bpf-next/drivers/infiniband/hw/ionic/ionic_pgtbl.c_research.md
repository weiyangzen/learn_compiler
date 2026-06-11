# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_pgtbl.c

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_pgtbl.c`
- Purpose: page-table buffer construction for MRs and other DMA-described resources, handling both direct contiguous mappings and multi-page translation tables.
- Important symbols: `ionic_pgtbl_init()` builds a translation buffer from either an `ib_umem` or a single DMA address; `ionic_pgtbl_page()` appends entries; `ionic_pgtbl_dma()` and `ionic_pgtbl_off()` compute firmware-facing DMA base and page offset; `ionic_pgtbl_unbuf()` tears the structure down.
- Dependencies/integration: uses RDMA UMEM block iteration (`rdma_umem_for_each_dma_block`), DMA streaming mapping for the page table buffer, and is consumed by MR registration and possibly queue/control object creation paths.
- Design notes: if `limit == 1`, no separate page-table buffer is allocated and the direct DMA is carried inline; multi-page mappings allocate a table of little-endian DMA entries.
- Risks: correctness depends on `page_size_log2`, `tbl_limit`, and `tbl_pages` staying coherent; single-page vs multi-page behavior is intentionally overloaded in `tbl_dma`/`tbl_buf`, which makes misuse easy.
- Study notes: compare this with `ionic_prep_reg()` in `ionic_datapath.c` to see how page-table DMA and offsets are embedded into REG_MR WQEs.
