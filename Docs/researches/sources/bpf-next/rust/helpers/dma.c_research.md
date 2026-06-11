# Research: sources/bpf-next/rust/helpers/dma.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/dma.c`
Purpose: Rust-callable DMA allocation/mapping/mask helpers.

Important symbols/configuration: `rust_helper_dma_alloc_attrs`, `dma_free_attrs`, `dma_set_mask*`, `dma_map_sgtable`, `dma_max_mapping_size`, `dma_set_max_seg_size`.

Dependencies/integration: Bridges `linux/dma-mapping.h` into Rust drivers.

Risks: DMA direction, coherency masks, sg-table mapping lifetime, and device capability setup are all correctness-critical and hardware-visible.

Study notes: This file represents one of the higher-risk FFI surfaces because misuse escapes type safety into device corruption.
