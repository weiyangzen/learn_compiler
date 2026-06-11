# Research: sources/bpf-next/include/linux/dma-buf-mapping.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-buf-mapping.h`
Purpose: helper API for turning physical vector ranges into an `sg_table` for dma-buf attachments, plus freeing that mapping.

Important symbols: `dma_buf_phys_vec_to_sgt()` and `dma_buf_free_sgt()`. Dependencies include dma-buf attachments, P2PDMA providers, `phys_vec`, scatterlists, and DMA direction.

Integration role: exporters/importers dealing with physical vectors or peer-to-peer memory can build scatter-gather views compatible with the dma-buf mapping model. Risk is that the file assumes the caller already understands P2PDMA vs normal memory constraints; there is no safety commentary here.

Study notes: this header is a narrow helper layer around dma-buf/sg machinery, not a full subsystem entry point.
