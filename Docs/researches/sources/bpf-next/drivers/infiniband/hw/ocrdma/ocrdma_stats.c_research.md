# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_stats.c

Source group: `group-002004-58cb2bb1fde9`
Grouped report: `Docs/researches/groups/group-002004-58cb2bb1fde9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_stats.c`
Purpose: statistics collection and debugfs exposure layer. It allocates DMA memory for firmware stats mailbox exchanges, periodically refreshes cached stats, exports formatted debugfs files, supports PMA counters for MAD handling, and exposes a reset-stats write interface.

Important symbols/configuration:
- Resource management: `ocrdma_alloc_stats_resources`, `ocrdma_release_stats_resources`.
- Formatting helpers: `ocrdma_add_stat` plus per-view renderers like `ocrdma_resource_stats`, `ocrdma_rx_stats`, `ocrdma_tx_stats`, `ocrdma_driver_dbg_stats`.
- Refresh path: `ocrdma_update_stats` throttles mailbox polling to roughly once per second.
- PMA integration: `ocrdma_pma_counters`.
- Debugfs operations: `ocrdma_dbgfs_ops_read`, `ocrdma_dbgfs_ops_write`, `ocrdma_add_port_stats`, `ocrdma_rem_port_stats`, global root setup/removal.

Dependencies:
- Uses firmware stats command backend `ocrdma_mbx_rdma_stats` and stats wire structs from `ocrdma_hw.h`/`ocrdma_sli.h`.
- Uses RDMA MAD/PMA definitions, debugfs, DMA allocation, mutexes, and helper macros like `convert_to_64bit` from headers not shown here.

Integration role:
- Hooks into device add/remove in `ocrdma_main.c`.
- Reuses the hardware mailbox path but keeps its own DMA buffer and mutex to serialize debugfs/PMA readers.
- Supplements firmware stats with software-side PD resource manager counters and async/CQE driver counters.

Risks:
- `ocrdma_alloc_stats_resources` leaks the DMA buffer if debugfs buffer allocation fails afterward; visible code returns `false` without freeing `mem->va`.
- Debugfs read path rejects partial reads and requires user buffer large enough for the whole formatted payload.
- The cached buffer size is fixed at `OCRDMA_MAX_DBGFS_MEM`; large debug views depend on careful truncation avoidance.
- `ocrdma_update_stats` assumes `dev->pd_mgr` exists when augmenting PD counters.

Study notes:
- This file is mostly presentation and polling logic; the true stats schema lives in `ocrdma_sli.h`.
- `ocrdma_driver_dbg_stats` is useful for mapping async/CQE error counters back to runtime error paths in `ocrdma_hw.c`.
