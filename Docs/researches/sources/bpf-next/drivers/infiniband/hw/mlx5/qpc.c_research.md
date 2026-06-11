# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/qpc.c

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/qpc.c`
- Purpose: lower-level QP/DCT/SQ/RQ command and resource-tracking layer. It registers EQ notifiers, tracks live resources in radix-tree/xarray tables, converts mlx5 command mailboxes, and serializes destruction against async events.
- Important symbols/configuration: `mlx5_init_qp_table()`/`mlx5_cleanup_qp_table()` install notifier handling. `create_resource_common()`, `destroy_resource_common()`, `modify_resource_common_state()`, `mlx5_get_rsc()`, `mlx5_core_put_rsc()` implement refcounted lifetime for QP/SQ/RQ event targets. `mlx5_qpc_create_qp()`, `mlx5_core_qp_modify()`, `mlx5_core_destroy_qp()`, `mlx5_core_create_rq_tracked()`, `mlx5_core_destroy_rq_tracked()`, `mlx5_core_create_sq_tracked()`, `mlx5_core_destroy_sq_tracked()` wrap firmware commands and tracking. DCTs are separate via `dct_xa`, `mlx5_core_create_dct()`, `mlx5_core_destroy_dct()`, and drain completion handling.
- Dependencies: mlx5 firmware command API (`mlx5_cmd_exec*`, `mlx5_cmd_do`), event queue notifications, debugfs/debug hooks, radix tree/xarray, and the `qp.h` API surface.
- Integration role: this file is the resource-control backend for `qp.c`; it ensures events cannot race with destruction by invalidating/deleting tracked entries only after firmware teardown succeeds.
- Risks: resource lifetime is subtle. `destroy_rq_tracked()` explicitly supports retry after failed FW destroy, while SQ destroy currently does not return an error. DCT and SRQ-like xarray patterns rely on `XA_ZERO_ENTRY` to avoid reusing IDs during concurrent recreate; readers should verify every destroy path preserves that pattern.
- Study notes: understand notifier flow first (`rsc_event_notifier()`), then the tracked create/destroy wrappers. The mailbox builder in `modify_qp_mbox_alloc()` is the key abstraction for generic QP modify.
