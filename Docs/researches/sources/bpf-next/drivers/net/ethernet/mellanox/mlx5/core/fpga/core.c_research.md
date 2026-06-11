# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.c`
- **Purpose/integration:** Top-level FPGA device manager: detects capability presence, queries load state, prints identity/version info, reserves resources for network-participating FPGA modes, registers EQ notifiers, and triggers health teardown on FPGA error events.
- **Key symbols/deps:** `mlx5_fpga_init()/cleanup()` manage `mdev->fpga`; `mlx5_fpga_device_start()/stop()` coordinate caps query, image status checks, GID reservation, error notifier registration, `conn_device_init()`, and sandbox bypass/reset operations. Error strings and event handlers translate firmware syndromes from `MLX5_EVENT_TYPE_FPGA_ERROR` / `_FPGA_QP_ERROR`.
- **Risks/study notes:** `mlx5_fpga_name()` uses a static buffer for unknown IDs, so it is not reentrant; stop path intentionally skips most work for “lookaside” FPGA IDs; state transitions are lock-protected but teardown is deferred via `mlx5_trigger_health_work()`, so later behavior is handled outside this file.
