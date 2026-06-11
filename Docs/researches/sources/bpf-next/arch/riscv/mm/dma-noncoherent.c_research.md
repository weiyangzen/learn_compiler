# Research: sources/bpf-next/arch/riscv/mm/dma-noncoherent.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/dma-noncoherent.c`
- Purpose and integration: DMA cache-maintenance backend for non-coherent devices, using standard CMOs or registered non-standard ops.
- Key symbols/config/deps/risks: `arch_sync_dma_for_device/cpu()`, `arch_dma_prep_coherent()`, and `arch_setup_dma_ops()` are the main interfaces; `riscv_cbom_block_size` and `noncoherent_cache_ops` select implementation. Study the warning/taint behavior: the code explicitly flags platforms whose cache-block size or lack of ops make DMA correctness out-of-spec.
