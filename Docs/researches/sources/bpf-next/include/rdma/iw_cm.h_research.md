# Research: sources/bpf-next/include/rdma/iw_cm.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/iw_cm.h`
- Purpose: kernel interface for the iWARP connection manager.
- Important symbols: `struct iw_cm_id`, `struct iw_cm_event`, `struct iw_cm_conn_param`, event enums (`IW_CM_EVENT_*`), callback typedefs (`iw_cm_handler`, `iw_event_handler`), and API entry points like `iw_create_cm_id`, `iw_cm_listen`, `iw_cm_connect`, `iw_cm_accept`, `iw_cm_disconnect`.
- Dependencies: includes `linux/in.h` and `rdma/ib_cm.h`; addresses are stored as `sockaddr_storage`.
- Integration role: provides the CM abstraction for iWARP transports, parallel to but distinct from the generic `rdma_cm` API. Providers also hook through `ib_device_ops` iWARP callbacks in `ib_verbs.h`.
- Risks: event delivery may occur before connect/accept calls return, so clients must be reentrancy-safe. Lifetime is split between CM client and provider via `add_ref`/`rem_ref`.
- Study notes: compare this header with `rdma_cm.h` to see what is transport-specific to iWARP versus generic RDMA CM behavior.
