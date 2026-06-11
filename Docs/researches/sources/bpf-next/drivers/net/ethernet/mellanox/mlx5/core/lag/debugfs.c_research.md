# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/debugfs.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/debugfs.c`
- Purpose: exposes read-only LAG state through debugfs.
- Important symbols: `type_show`, `port_sel_mode_show`, `state_show`, `flags_show`, `mapping_show`, `members_show`, and the add/remove helpers.
- Dependencies: `lag.h`, debugfs, seq_file helpers, and LAG query helpers like `mlx5_get_str_port_sel_mode()` and `mlx5_infer_tx_enabled()`.
- Integration role: provides lightweight observability into active LAG mode, port-selection mode, state, flags, bucket mapping, and member device names under each device’s debugfs tree.
- Risks: most show functions return `-EINVAL` when LAG is inactive, so consumers must tolerate disappearing/invalid views. Output depends on holding `ldev->lock` only while snapshotting state; formatting happens after unlock.
- Study notes: useful as a reference for what LAG state the driver considers externally meaningful.
