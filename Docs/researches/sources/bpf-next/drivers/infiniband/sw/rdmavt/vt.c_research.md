# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/vt.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/vt.c`
- Purpose: rdmavt module entry/exit and the common `ib_device_ops` registration layer that exposes QP/SRQ/CQ/AH/MR/PD functionality to RDMA core.
- Important symbols: `rvt_dev_ops` installs nearly all verbs hooks; `rvt_register_device()` validates driver callback support, initializes subsystems, sets uverbs command mask, and registers with IB core; `rvt_alloc_device()/rvt_dealloc_device()` wrap device allocation; `rvt_query_*` and port/device helpers are generic implementations.
- Dependencies: depends on every local subsystem header and many driver callbacks in `rdi->driver_f`; registration order matters: QP, SRQ, multicast, MR, WSS, then IB core registration.
- Integration role: this is the hub between concrete low-level drivers and the shared software transport library. Drivers populate `rvt_dev_info`, callbacks, and port data; `vt.c` turns that into a usable RDMA device.
- Risks: `check_support()` hard-codes callback requirements per verb. Missing or inconsistent callbacks make registration fail early. Cleanup unwinds only some initialized subsystems, so init ordering is important.
- Study notes: start here to understand subsystem ownership, object sizes (`INIT_RDMA_OBJ_SIZE`), and which rdmavt pieces are mandatory versus driver-supplied.
