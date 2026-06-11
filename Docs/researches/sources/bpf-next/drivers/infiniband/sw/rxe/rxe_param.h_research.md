# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_param.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_param.h`
- Purpose: Central default/limit constants for RXE device, port, queue, and timing parameters.
- Important symbols: `rxe_mtu_int_to_enum()` and `eth_mtu_int_to_enum()` convert Ethernet MTU into IB MTU; `enum rxe_device_param`, `enum rxe_port_param`, and `enum rxe_port_info_param` encode defaults such as queue limits, supported device caps, retry-related thresholds, and vendor ID.
- Dependencies/config: Includes user ABI header `rdma_user_rxe.h`; many constants are later copied into `ib_device_attr`/`ib_port_attr`.
- Integration role: Used during device initialization and validation paths such as QP/SRQ/CQ limit checks.
- Risks/study notes: Capability bits advertise optional features (`IB_DEVICE_FLUSH_*`, `IB_DEVICE_ATOMIC_WRITE`, ODP-related access elsewhere); these values must stay consistent with actual implementation.
