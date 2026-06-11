# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_ibdev.c

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_ibdev.c`
- Purpose: top-level RDMA device registration and teardown for the `ionic` auxiliary driver, plus `ib_device_ops` for capability queries and core verbs wiring.
- Important symbols: `ionic_dev_ops` binds verbs/control/data-path entry points; `ionic_query_device()`, `ionic_query_port()`, `ionic_get_port_immutable()`, and `ionic_get_dev_fw_str()` expose device/port identity; `ionic_create_ibdev()` and `ionic_destroy_ibdev()` manage lifetime.
- Integration role: bridges the NIC auxiliary device (`auxiliary_driver`) to the RDMA core object model (`ib_alloc_device`, `ib_register_device`, `ib_device_set_netdev`), and initializes per-device resources such as xarrays, resource ID allocators, admin queues, and stats.
- Config/capability notes: reports Ethernet link layer, one port, RoCE UDP encapsulation, max SGE limits derived from `ionic_fw.h` sizing helpers, and queue counts from `lif_cfg`.
- Risks: teardown ordering matters because admin, stats, xarrays, and registered objects all cross-reference each other; `ionic_disassociate_ucontext()` is intentionally a no-op to avoid user-context blocking during cleanup, which is useful but changes cleanup expectations.
- Study notes: this file gives the architectural map of the driver. After this, read `ionic_ibdev.h` for object layout, then `ionic_lif_cfg.c` for capability population, then datapath/control-path files.
