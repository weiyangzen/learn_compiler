# Research: sources/bpf-next/drivers/infiniband/hw/irdma/cm.h

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/cm.h`
- Purpose: declarations, constants, protocol structs, state enums, and object models for the `irdma` connection manager.
- Important symbols/config: MPA constants (`IEFT_MPA_KEY_*`, `IETF_*`), timer/retry defaults, TCP option IDs, CM node states (`enum irdma_cm_node_state`), event types, and the primary structs `irdma_cm_listener`, `irdma_cm_node`, `irdma_cm_info`, `irdma_cm_event`, `irdma_cm_core`.
- ABI/protocol relevance: `struct ietf_mpa_v1`, `ietf_mpa_v2`, and `ietf_rtr_msg` model the on-wire MPA negotiation format; `irdma_cm_tcp_context` tracks the software TCP state carried into hardware offload setup.
- Integration role: defines the private CM subsystem contract used by `cm.c` and other unseen `irdma` sources. Function declarations expose external touchpoints like ARP/qhash control, CM start/stop, and interface notifications.
- Risks: many operational defaults are compile-time constants here, so behavior such as retry counts, timeouts, MSS fallback, and buffer sizing is policy baked into the driver; `IRDMA_MAX_CM_BUF` bounds private data handling throughout `cm.c`.
- Study notes: this header is the map for understanding `cm.c`; start by learning `irdma_cm_node` fields and state enums, then match them to transitions in the implementation.
