# Research: sources/bpf-next/drivers/net/ethernet/sfc/rx_common.c

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/rx_common.c`
- Purpose: shared RX queue infrastructure: descriptor refill, page recycling, queue probe/init/fini, XDP queue registration, GRO-frag delivery, RSS default setup, filter-spec comparison/hashing, and optional RFS acceleration plumbing.
- Important symbols/configuration: module param `rx_refill_threshold`; recycle-ring management via `efx_reuse_page()`/`efx_recycle_rx_pages()`; `efx_init_rx_buffers()` allocates and DMA-maps page batches while carving multiple buffers per page; `efx_fast_push_rx_descriptors()` is the main refill policy; RFS code uses `struct efx_arfs_rule` plus hash-table helpers behind `CONFIG_RFS_ACCEL`.
- Dependencies/integration/risk/study: depends on hardware RX callbacks (`rx_probe/init/write/remove`), DMA API, XDP core, ethtool RSS context storage, and filter operations from `efx_nic_type`. Risks are page lifetime/refcount correctness, refill starvation fallback, and RFS hash/filter consistency under concurrent expiry/insertion.
