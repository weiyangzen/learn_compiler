# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/main.c

Source group: `group-001996-abb0978084c2`
Grouped report: `Docs/researches/groups/group-001996-abb0978084c2_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/main.c`
- Purpose: driver bring-up/teardown and top-level RDMA device implementation. It wires `mlx4_ib` into the auxiliary bus, fills `ib_device_ops`, manages ports/GIDs/P_Keys/flows/stats/ucontext/PD/XRCD, and translates mlx4 core events into RDMA events.
- Important symbols:
  - `mlx4_ib_probe()` / `mlx4_ib_remove()`: full device lifecycle, including UAR/PD allocation, node data init, MAD/SR-IOV init, netdev notifier registration, and cleanup.
  - `mlx4_ib_dev_ops` plus optional `*_wq_ops`, `*_mw_ops`, `*_xrc_ops`, `*_fs_ops`: feature-gated verbs surface.
  - Query/modify path: `mlx4_ib_query_device()`, `__mlx4_ib_query_port()`, `__mlx4_ib_query_gid()`, `__mlx4_ib_query_pkey()`, `mlx4_ib_modify_device()`, `mlx4_ib_modify_port()`.
  - RoCE GID table programming: `mlx4_ib_add_gid()`, `mlx4_ib_del_gid()`, `mlx4_ib_update_gids_*()`.
  - Flow steering: `parse_flow_attr()`, `__mlx4_ib_create_flow()`, `mlx4_ib_create_flow()`, `mlx4_ib_destroy_flow()`.
  - Event handling: `mlx4_ib_event()`, `mlx4_sched_ib_sl2vl_update_work()`, bonded-port helpers.
- Dependencies/configuration:
  - Depends on RDMA core verbs/uverbs, netdevice/bonding/devlink, mlx4 command/qp APIs, and firmware capability flags.
  - Feature exposure is conditional on caps such as RSS, XRC, mem windows, DMFS, RoCE v1/v2, diagnostic counters, and bonding.
  - Module parameter `sm_guid_assign` controls alias GUID behavior exposure.
- Integration role: this is the module’s orchestrator. It exposes all entrypoints used by userspace and kernel RDMA clients, initializes `mad.c`/`mcg.c` subsystems, and connects mlx4 core notifications to the higher-level IB device.
- Risks:
  - Probe error unwind is long and nontrivial; resource ordering bugs are plausible.
  - Bonding special-cases port numbering, GID programming, counter sharing, and flow mirroring; changes here can desynchronize host view vs hardware view.
  - Flow steering parsing is strict and rejects unsupported trailing fields; ABI-visible behavior depends on those checks.
  - GID add/delete keeps software refcounts plus hardware table state; failures after software mutation must be rolled back correctly.
- Study notes: read `mlx4_ib_probe()` as the subsystem map, then use `mlx4_ib_dev_ops` as the index of externally visible behavior.
