# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.c`
- Adds PCIe congestion event support backed by a general-object firmware resource. It creates/destroys/queries a `PCIE_CONG_EVENT` object, tracks last inbound/outbound congestion state, updates per-transition counters, and exposes them through an ethtool stats group.
- Configuration is sourced from devlink driverinit params (`*_IN_LOW/HIGH`, `*_OUT_LOW/HIGH`) and validated so low < high on each direction. Depends on EQ object-change notifications and firmware general-object commands. Risks: stale events are counted but otherwise ignored, init fails hard on invalid thresholds, and stats updates are single-threaded workqueue state transitions without extra locking.
