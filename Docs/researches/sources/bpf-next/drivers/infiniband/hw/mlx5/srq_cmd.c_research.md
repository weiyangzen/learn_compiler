# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/srq_cmd.c

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/srq_cmd.c`
- Purpose: firmware command backend for SRQ/XRC SRQ/XRQ/RMP objects, plus SRQ table event tracking.
- Important symbols/configuration: command builders are split by hardware mode and SRQ type: `create_srq_cmd()`, `create_xrc_srq_cmd()`, `create_rmp_cmd()`, `create_xrq_cmd()` and paired destroy/query/arm helpers. `create_srq_split()` chooses legacy SRQ commands when `!dev->mdev->issi`, otherwise uses XSRQ/XRQ/RMP objects based on `srq->common.res`. `mlx5_cmd_create_srq()` stores created objects in `srq_table.array` with refcount/completion init. `srq_event_notifier()` translates EQ events to SRQ callbacks with refcount protection.
- Dependencies: mlx5 command API/macros, ib_umem PAS population, xarray/notifier infrastructure, and `qp.h` only for `mlx5_core_res_put`.
- Integration role: this is the SRQ equivalent of `qpc.c`, isolating firmware mailbox encoding and event-safe lifetime from higher-level verbs code.
- Risks: there are several object encodings with subtly different fields (`srqc`, `xrc_srqc`, `rmpc`, `xrqc`); bugs here can be type-specific. Destroy uses `XA_ZERO_ENTRY` to prevent ID reuse races, mirroring DCT handling.
- Study notes: start with `mlx5_cmd_create_srq()` and follow the `in->type` / `dev->mdev->issi` dispatch tree.
