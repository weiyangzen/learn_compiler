# Research: sources/bpf-next/drivers/dma-buf/dma-buf-mapping.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-buf-mapping.c`
- Purpose: provides exporter-side helpers for turning MMIO physical vectors into DMA-mapped SG tables and tearing them down.
- Key symbols/config: `fill_sg_entry()`, `calc_sg_nents()`, private `struct dma_buf_dma`, exported `dma_buf_phys_vec_to_sgt()` and `dma_buf_free_sgt()`.
- Dependencies/integration: depends on `dma_resv_assert_held()`, P2P DMA routing (`pci_p2pdma_map_type`, `pci_p2pdma_bus_addr_map`), IOVA helpers, `dma_map_phys()`, and SG-table APIs.
- Risks/study notes: this intentionally builds SG tables with no CPU page linkage (`sg_set_page(..., NULL, 0, 0)`) and sets `orig_nents = 0` so importers can detect “DMA-only” tables. Error unwinding differs across bus-address, IOVA, and host-mapped paths; understanding which path sets `dma->state` is central.
