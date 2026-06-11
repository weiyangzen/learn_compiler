# Research: sources/bpf-next/drivers/vdpa/mlx5/core/mr.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/mlx5/core/mr.c`
mlx5 memory-region subsystem: builds direct MRs from `vhost_iotlb` mappings, stitches them into indirect keys, manages DMA fallback MRs, and defers destruction via a GC workqueue. Key routines are `create_user_mr()`, `create_dma_mr()`, `mlx5_vdpa_create_mr()`, `mlx5_vdpa_update_mr()`, `mlx5_vdpa_update_cvq_iotlb()`, and the async command batching for direct key create/destroy. Risks are high here: SG construction and gap-filling are intricate, map changes intentionally leave old MRs alive for a delay, and correctness relies on external locking/state coordination with the net driver.
