# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/events.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/events.c`
- **Purpose/integration:** Central event dispatcher for mlx5 core async EQEs. It registers notifier entries for selected event types, handles a few in-core concerns locally (temperature, module, PCIe power), and forwards many firmware events unchanged to upper consumers (`mlx5e`, `mlx5_ib`) through `fw_nh`.
- **Key symbols/deps:** `struct mlx5_events` owns a singlethread workqueue, copied notifier table, `fw_nh` atomic notifier chain, `sw_nh` blocking notifier chain, PME stats, and deferred `pcie_core_work`. `mlx5_events_start()/stop()` bind/unbind via `mlx5_eq_notifier_register()`. Optional HWMON integration prints sensor names when `CONFIG_HWMON` is enabled.
- **Risks/study notes:** `MLX5_EVENT_TYPE_GENERAL_EVENT` is registered twice on purpose, once for `pcie_core()` and once for `forward_event()`, so subtype filtering matters; workqueue teardown relies on `flush_workqueue()` after unregister; stats increments are unsynchronized but probably acceptable for counters.
