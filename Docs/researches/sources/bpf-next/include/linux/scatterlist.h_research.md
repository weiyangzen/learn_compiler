# Research: sources/bpf-next/include/linux/scatterlist.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/scatterlist.h`
Purpose: core scatter-gather memory descriptor API for DMA, block, and I/O subsystems. It defines `struct scatterlist`, `sg_table`, chaining semantics, DMA metadata accessors, and multiple iterator families.
Key symbols: encoded `page_link` flags (`SG_CHAIN`, `SG_END`), navigation helpers (`sg_next()`, `for_each_sg*`), page/buffer setters (`sg_set_page()`, `sg_set_buf()`, `sg_set_folio()`), DMA flag helpers, allocation/free APIs, copy helpers, and page/mapping iterators (`sg_page_iter`, `sg_mapping_iter`).
Integration / risks / study notes: low bits of `page_link` are overloaded, so direct page pointer manipulation is unsafe outside helpers. Correctness depends on mapped vs original `nents`, chain markers, and config-gated layout fields (`CONFIG_NEED_SG_DMA_LENGTH`, `CONFIG_NEED_SG_DMA_FLAGS`); misuse can break DMA unmap logic or iterator bounds.
