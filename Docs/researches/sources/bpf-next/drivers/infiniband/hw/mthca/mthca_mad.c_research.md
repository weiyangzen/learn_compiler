# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mad.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mad.c`
- Purpose: management datagram processing, SM MAD snooping, trap forwarding, and MAD agent lifecycle.
- Important symbols: `mthca_process_mad()`, `smp_snoop()`, `node_desc_override()`, `forward_trap()`, `mthca_create_agents()`, `mthca_free_agents()`, `mthca_update_rate()`.
- Dependencies: RDMA MAD/SMI APIs, `mthca_MAD_IFC()` command wrapper, AH creation/destruction, port query.
- Integration role: firmware-backed MAD path for SMA/PMA/vendor MADs, plus driver-side bookkeeping to synthesize RDMA core events and maintain SM address handles.
- Risks: accepted MAD classes/methods are tightly filtered; trap forwarding assumes mlx hardware does not retain AH after post; SM AH swapping is lock-protected but lifetime-sensitive.
- Study notes: after successful PortInfo `SET`, the driver may emit `IB_EVENT_CLIENT_REREGISTER` and `IB_EVENT_LID_CHANGE`; node description in GET_RESP is overridden from `ib_device.node_desc`.
