# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_hw_stats.c

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_hw_stats.c`
- Purpose: implements global hardware stats and per-counter/per-QP stats plumbing on top of RDMA core `rdma_hw_stats` and `rdma_counter`.
- Important symbols: `ionic_init_hw_stats()` fetches and normalizes global stat headers; `ionic_get_hw_stats()` fetches current values; `ionic_alloc_counters()`, `ionic_counter_alloc_stats()`, `ionic_counter_bind_qp()`, and `ionic_get_qp_stats()` provide per-counter aggregation over bound QPs.
- ABI/config relevance: admin opcodes `IONIC_V1_ADMIN_STATS_HDRS`, `IONIC_V1_ADMIN_STATS_VALS`, `IONIC_V1_ADMIN_QP_STATS_HDRS`, and `IONIC_V1_ADMIN_QP_STATS_VALS` are the firmware interface; stat typing/offset decoding comes from `ionic_v1_stat_*` helpers in `ionic_fw.h`.
- Dependencies/integration: uses admin queue submission through `ionic_admin_post()`/`ionic_admin_wait()`, DMA streaming mappings for PAGE_SIZE buffers, xarray storage for active counters, and `ib_set_device_ops()` to install either port stats ops or counter ops based on `lif_cfg.stats_type`.
- Risks: buffer lifetime/error cleanup is manual and easy to get wrong; stats descriptors are firmware-defined, so malformed offsets/types return `~0ull`; QP stats aggregation walks a mutable list of bound QPs without visible locking in this file, so synchronization expectations live elsewhere.
- Study notes: the code assumes one-page descriptor/value buffers; if firmware ever exposes more stats than fit in PAGE_SIZE, this layer would need redesign rather than a trivial constant change.
