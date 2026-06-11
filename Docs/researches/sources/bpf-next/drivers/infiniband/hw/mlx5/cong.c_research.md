# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/cong.c

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/cong.c`
Purpose: debugfs-based congestion-control parameter inspection and modification for RoCE congestion settings.

- Important symbols: `mlx5_ib_init_cong_debugfs()`, `mlx5_ib_cleanup_cong_debugfs()`, `mlx5_ib_get_cc_params()`, `mlx5_ib_set_cc_params()`, `mlx5_ib_param_to_node()`, `mlx5_get_cc_param_val()`, `mlx5_ib_set_cc_param_mask_val()`.
- Configuration/details: parameters are split across three node types (`RP`, `NP`, `GENERAL`); file names come from `mlx5_ib_dbg_cc_name[]`; debugfs is only created when `cc_query_allowed` and `cc_modify_allowed` are supported, with extra gating for `roce_cc_general`.
- Dependencies: debugfs, firmware congestion query/modify commands via `cmd.h`, mlx5 capability checks, native-port resolution for lag/port affiliation.
- Integration role: operator/debug tooling, not fast path. It exposes live CC knobs to userspace for inspection/tuning without adding generic netlink or sysfs ABI.
- Risks: raw debugfs writes accept integer text with minimal semantic validation; field-select masks must match firmware layout exactly; port numbering is zero-based in local storage but translated to 1-based when talking to hardware.
- Study notes: the main logic is mapping a debugfs file index to a congestion mailbox field and the correct `field_select` mask.
