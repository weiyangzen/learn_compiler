# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.c`
- Purpose: core implementation of mlx5 link aggregation across peer PFs, including bonding event tracking, mode selection, LAG FW object lifecycle, shared-FDB setup, demux flow tables, port mapping, and device/netdev membership management.
- Important symbols: `struct mlx5_lag` lifecycle helpers (`mlx5_lag_dev_alloc`, add/remove mdev/netdev), mode control (`mlx5_activate_lag`, `mlx5_disable_lag`, `mlx5_deactivate_lag`, `mlx5_modify_lag`), bonding work (`mlx5_do_bond_work`, `mlx5_lag_netdev_event`), demux APIs, and many exported query helpers.
- Dependencies: bonding notifier APIs, devcom peer coordination, eswitch/shared-FDB/offload helpers, flow-steering APIs, port-speed APIs, debugfs, multipath/mpesw/port-selection submodules, and many core mlx5 command helpers.
- Integration role: this is the orchestration layer that decides when hardware LAG should exist based on netdev bonding state and device capabilities. It coordinates firmware `CREATE_LAG`/`MODIFY_LAG`/`DESTROY_LAG`, optional hash-based port selection, SR-IOV/shared-FDB specifics, active-backup drop rules, demux tables, and rescanning auxiliary devices when mode changes affect IB/eswitch consumers.
- Concurrency/state: global `lag_lock` protects quick queries; `ldev->lock` protects mode/state transitions; devcom component locks serialize cross-device changes. Workqueue-based rebonding avoids doing heavy reconfiguration in notifier context.
- Risks: this file has dense policy. Correctness depends on consistent mapping between xarray indices, device indices, and “sequence” positions (`master` first). Active-backup and hash modes have different port-map semantics; shared-FDB activation temporarily removes/re-adds devices. Error unwinding during activation can trigger driver rescans and rep reloads. Many decisions are capability- and eswitch-mode-sensitive.
- Study notes: read in layers: membership management, bond tracker updates, LAG create/modify/destroy, then special cases (shared FDB, MPESW, demux rules, speed propagation). The master-device marking via xarray mark is central to deterministic ordering.
