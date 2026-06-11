# Research: sources/bpf-next/rust/helpers/scatterlist.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/scatterlist.c`
Purpose: Exposes scatterlist DMA accessor and unmap helpers.

Important symbols/configuration: `rust_helper_sg_dma_address`, `sg_dma_len`, `sg_next`, `dma_unmap_sgtable`.

Dependencies/integration: Supports Rust DMA code traversing mapped SG tables.

Risks: Only valid after proper DMA mapping; misuse can read stale or unmapped addresses.

Study notes: Pairs naturally with `dma.c`.
