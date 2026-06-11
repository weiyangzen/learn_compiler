# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/qp.h

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/qp.h`
- Purpose: local interface for QP-table/resource-management code and core QP/DCT/SQ/RQ helpers used by `qp.c` and related modules.
- Important symbols/configuration: `struct mlx5_qp_table` combines EQ notifier state, `xarray dct_xa`, radix-tree tracking, and a spinlock. Prototypes expose lifecycle operations for QP/DCT resources, tracked SQ/RQ creation/destruction, resource refcounting (`mlx5_core_res_hold/put`), delay-drop configuration, XRCD allocation, QP counters, QP event workqueue init/cleanup, and rate conversion.
- Dependencies: depends on `struct mlx5_ib_dev`, `mlx5_core_qp`, `mlx5_core_dct`, and common resource types from the broader mlx5 IB driver.
- Integration role: this header is the narrow contract between verbs-facing QP code and lower-level qpc/resource tracking in `qpc.c`.
- Risks: small API surface but it encodes ownership rules indirectly; callers must understand which helpers create tracked resources versus plain firmware objects.
- Study notes: use this as the map for what `qpc.c` owns versus what `qp.c` assembles.
