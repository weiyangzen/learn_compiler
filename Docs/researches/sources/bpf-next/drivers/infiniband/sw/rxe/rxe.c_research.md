# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe.c`
- Purpose: top-level RXE device/module lifecycle, device/port parameter initialization, and RDMA link registration.
- Important symbols: `rxe_init_device_param()` fills `ib_device_attr`; `rxe_init_port_param()`/`rxe_set_mtu()` configure port state; `rxe_add()` creates a device on a netdev; `rxe_newlink()/rxe_dellink()` implement `rdma_link_ops`; module init allocates workqueue, namespace, notifier, and link registration.
- Dependencies: network stack, namespace support, workqueue support, pool init helpers, and optional ODP via `rxe_ib_dev_odp_ops`.
- Integration role: this is the RXE-specific analog to rdmavt’s `vt.c`, but for a pure software RoCE device tied to a Linux netdev.
- Risks: netdev lifecycle integration is central; creation is rejected on VLAN devices. ODP capabilities are conditionally advertised and extra ops are installed only when enabled.
- Study notes: read together with `rxe.h` and `rxe_loc.h` to understand which subsystems are initialized here versus elsewhere.
