# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_offload.h

Source group: `group-002430-2b840a6f6ff1`
Grouped report: `Docs/researches/groups/group-002430-2b840a6f6ff1_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_offload.h`
- Purpose: public offload interface between the base driver and offload clients/modules.
- Important symbols: `struct cxgb3_client` defines client callbacks for add/remove, per-opcode CPL handlers, redirect handling, and async events. Offload event constants (`OFFLOAD_STATUS_UP`, `OFFLOAD_PORT_DOWN`, etc.) are the shared event ABI.
- TID model: `struct t3c_tid_entry`, `union listen_entry`, `union active_open_entry`, `struct tid_info`, and `struct t3c_data` define the runtime connection namespace and release-work infrastructure used by `cxgb3_offload.c`.
- CPL semantics: `cxgb3_cpl_handler_func`, `cpl_handler_func`, `cplhdr()`, message priorities (`CPL_PRIORITY_*`), and return flags (`CPL_RET_*`) formalize how received CPL messages are dispatched and how handlers report buffer ownership/errors.
- Integration role: exposes activation hooks (`cxgb3_adapter_ofld`, `cxgb3_offload_activate`, `cxgb3_offload_deactivate`), client registration APIs, TID allocation/removal helpers, and the `T3C_DATA(dev)` accessor that aliases `t3cdev->l4opt`.
- Dependencies: pulls in `l2t.h`, `t3cdev.h`, and `t3_cpl.h`; assumes `struct adapter` exists externally.
- Risks: `T3C_DATA(dev)` is a type-punning macro over `l4opt`; misuse would be hard to debug. The cacheline alignment annotations in `tid_info` signal lock contention concerns; layout changes here would have performance implications.
- Study notes: this header is the contract for any TOE/RDMA/iSCSI consumer. Read it together with `cxgb3_offload.c` and `l2t.h` to understand which fields are lifetime-owned by the core driver versus clients.
