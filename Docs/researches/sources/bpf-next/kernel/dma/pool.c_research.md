# Research: sources/bpf-next/kernel/dma/pool.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/dma/pool.c`
- Purpose: implements coherent atomic DMA pools, including early sizing, zone-specific pools, background expansion, and debugfs reporting.
- Important symbols/config: global pools `atomic_pool_dma`, `atomic_pool_dma32`, `atomic_pool_kernel`; boot param `coherent_pool`; worker `atomic_pool_work`; init via `postcore_initcall(dma_atomic_pool_init)`.
- Dependencies/integration: uses `gen_pool`, CMA (`dma_alloc_from_contiguous()`), optional remapping under `CONFIG_DMA_DIRECT_REMAP`, memory encryption toggling via `set_memory_decrypted()/encrypted()`, and debugfs under `dma_pools/`.
- Risks/study notes: expansion path intentionally leaks on decrypt/encrypt mismatch to avoid unsafe recovery; pool selection is heuristic (`dma_guess_pool()` fallback order); exhaustion only warns, so higher layers must handle `NULL`; decrypted pool memory is persistent because pools do not shrink.
