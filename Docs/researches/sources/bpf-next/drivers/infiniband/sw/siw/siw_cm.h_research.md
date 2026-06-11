# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_cm.h

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_cm.h`
- Purpose: declares connection-endpoint (`siw_cep`) state, MPA handshake storage, CM work item types, timeout constants, and CM API prototypes.
- Important symbols/configuration: `enum siw_cep_state` defines the CM state machine; `struct siw_mpa_info` stores MPA headers/private data/v2 control; `MPAREQ_TIMEOUT` and `MPAREP_TIMEOUT` set responder/initiator handshake deadlines.
- Dependencies/integration: imports socket/TCP and IW CM headers; `sk_to_qp()` and `sk_to_cep()` macros are the bridge from `sk_user_data` to SIW objects and are used in both CM and QP socket callbacks.
- Risks: `provider_data`/`sk_user_data` conventions are subtle and overloaded; callers must respect the documented meaning differences between listener IDs, passive accepted IDs, and active IDs.
- Study notes: read this before `siw_cm.c`; it is the minimal map of CEP ownership, workqueue usage, and handshake buffers.
