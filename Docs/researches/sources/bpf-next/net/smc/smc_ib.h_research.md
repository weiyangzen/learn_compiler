# Research: sources/bpf-next/net/smc/smc_ib.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_ib.h`
Purpose: declarations and lightweight helpers for the RDMA device layer.

Important symbols/config:
- Limits: `SMC_MAX_PORTS`, `SMC_GID_SIZE`, `SMC_IB_MAX_SEND_SGE`.
- Structs: `smc_ib_devices`, `smc_ib_device`.
- Helpers: `smc_ib_gid_to_ipv4`, `smc_ib_net`.

Dependencies/integration:
- Exposes the RDMA-side state consumed by core and LLC code, including per-port pnetid, port state, CQ handles, and link counters.
- Public prototypes cover client registration, DMA mapping, PD/QP/MR operations, and device listing netlink dumps.

Risks:
- `smc_ib_device` aggregates both management-plane state and hot-path counters; locking expectations are external.
- `smc_ib_net()` reads RDMA netns through `read_pnet`, so callers must understand that this is the transport namespace anchor.

Study notes:
- Use this header to decode fields touched in `smc_link` initialization and failure paths.
