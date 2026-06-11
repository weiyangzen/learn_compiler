# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pagealloc.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pagealloc.c`
Purpose: firmware page supply/reclaim manager for mlx5. It owns host page allocation, DMA mapping, per-function tracking, firmware `MANAGE_PAGES`/`QUERY_PAGES` commands, and async EQ-driven page requests.

Important symbols/configuration: `mlx5_pages_req` carries EQ requests into `pages_work_handler`; `fw_page` tracks one system page split into `MLX5_ADAPTER_PAGE_SIZE` chunks via `bitmask/free_count`; pages are indexed per function in `dev->priv.page_root_xa`; `MAX_RECLAIM_NPAGES` caps FW reclaim bursts to 50000 pages.

Dependencies/integration: uses mlx5 command interface (`mlx5_cmd_*`), EQ notifier registration, xarray/rbtree/list bookkeeping, DMA APIs, per-device counters (`page_counters`, `fw_pages`), debugfs hooks, and timeout helper `mlx5_tout_ms()`.

Risks: correctness depends on external serialization around `dev->priv.free_list` and `page_root_xa`; `release_all_pages()` force-frees all tracked chunks regardless of FW state; reclaim has a special `-ENXIO` path that synthesizes returned pages when FW is gone; `alloc_system_page()` retries DMA mappings if bus address 0 appears because FW forbids physical address 0.

Study notes: startup path is `mlx5_satisfy_startup_pages()` then later `mlx5_reclaim_startup_pages()`; runtime requests arrive via `req_pages_handler()` EQ events and are deferred to a singlethread workqueue; page ownership is tracked per function type (`SELF/HOST_PF/VF/EC_VF/SF`) so SR-IOV teardown can wait on outstanding pages.
