# Research: sources/bpf-next/net/core/netdev_config.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/netdev_config.c`
- Purpose: computes effective RX queue configuration for a device/queue, combining driver defaults with runtime memory-provider overrides.
- Important symbols: `__netdev_queue_config()` zeroes `struct netdev_queue_config`, optionally calls `ndo_default_qcfg`, validates through `ndo_validate_qcfg`, then overrides `qcfg->rx_page_size` from `rxq->mp_params`; exported wrappers are `netdev_queue_config()` and `netdev_queue_config_validate()`.
- Dependencies/config: requires `dev->queue_mgmt_ops`; memory-provider override comes from `struct pp_memory_provider_params` on the RX queue.
- Integration role: central helper for drivers and reconfiguration code so queue restart logic sees a consistent derived config instead of raw user state.
- Risks: only `rx_page_size` is overridden here, so future memory-provider knobs must be added explicitly; validation may run twice with different effective config.
- Study notes: this file is small but pivotal for `netdev_rx_queue_reconfig()` in `netdev_rx_queue.c`.
