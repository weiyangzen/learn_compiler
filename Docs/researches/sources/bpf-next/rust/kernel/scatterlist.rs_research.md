# Research: sources/bpf-next/rust/kernel/scatterlist.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/scatterlist.rs`
- Purpose: safe wrappers for DMA scatter-gather tables, including owned Rust-built tables and borrowed views of C-managed `sg_table`s.
- Important symbols: `SGEntry`, `SGTable<Borrowed>`, `SGTable<Owned<P>>`, `Owned<P>`, `RawSGTable`, `DmaMappedSgt`, `SGTableIter`; owned construction uses `page::AsPageIter`, `VmallocPageIter`, `Devres`, and `dma_map_sgtable`.
- Integration/risk/study notes: depends heavily on `bindings::sg_*`, DMA mapping APIs, and device binding state. Drop order is critical: unmap DMA, free `sg_table`, then release backing pages. Borrowed iteration does not guarantee DMA mapping persists if the bound device is later unbound.
