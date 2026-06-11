# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_main.c

Source group: `group-002004-58cb2bb1fde9`
Grouped report: `Docs/researches/groups/group-002004-58cb2bb1fde9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_main.c`
Purpose: module entrypoint and RDMA-device integration layer. It registers the OCRDMA driver with the underlying `be_roce` transport, sets up `ib_device_ops`, exposes sysfs attributes, allocates/free driver-global resources, and coordinates add/remove/shutdown flows.

Important symbols/configuration:
- `ocrdma_dev_ops` and `ocrdma_dev_srq_ops`: hook verbs entrypoints and object sizing into RDMA core.
- `ocrdma_register_device`: populates GUID, node description/type, port count, netdev association, DMA segment size, and registers the IB device.
- `ocrdma_add` / `ocrdma_remove`: top-level probe/remove equivalents for the `be_roce` side.
- Sysfs: `hw_rev` and `hca_type`.
- Event and link-state plumbing: `ocrdma_event_handler`, `ocrdma_update_link_state`, `ocrdma_dispatch_port_active/error`.
- Module lifecycle: `ocrdma_init_module`, `ocrdma_exit_module`.

Dependencies:
- RDMA core headers for verbs, MAD, addressing, port immutables.
- Network stack helpers like `addrconf_addr_eui48`.
- Driver-local subsystems: verbs, AH, HW, stats, BE transport ABI, userspace ABI header `rdma/ocrdma-abi.h`.

Integration role:
- This is the driver’s glue code between PCI/NIC-facing `be_roce` callbacks and the RDMA core registration model.
- It sequences initialization as: allocate device -> init hardware -> allocate software resources -> initialize service level -> register IB device -> query/update link -> install stats and EQD work.
- It also ensures removal tears down workqueues, unregisters from RDMA core, releases stats/resources, and shuts down hardware.

Risks:
- `ocrdma_alloc_resources` checks `dev->attr.max_qp` before allocating `qp_tbl`; correctness depends on hardware attributes already being queried in `ocrdma_init_hw`.
- Error unwinding is centralized but coarse; failures after partial registration or resource creation rely on cleanup helpers being idempotent.
- SRQ ops are conditionally enabled only for `OCRDMA_ASIC_GEN_SKH_R`; any mismatch with firmware capability reporting would surface as feature skew.
- Link-state initialization suppresses an initial port error event until `OCRDMA_FLAGS_LINK_STATUS_INIT` is set.

Study notes:
- Use this file to understand full-driver lifecycle and RDMA core exposure.
- Follow call chains from `ocrdma_dev_ops` into verbs/HW code when studying a specific verb.
