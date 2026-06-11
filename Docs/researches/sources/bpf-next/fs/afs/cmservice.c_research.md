# Research: sources/bpf-next/fs/afs/cmservice.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/cmservice.c`
Purpose: server-side dispatch and unmarshalling for incoming cache-manager RPCs such as callback breaks, callback-state init, probe, and capability queries. Key symbols: `afs_cm_incoming_call()`, per-op `afs_call_type` tables, `afs_deliver_cb_*()` unmarshallers, `SRXAFSCB_*` workers, `afs_abort_service_call()`.
Dependencies: `internal.h` call machinery, RxRPC service callbacks, protocol headers (`afs_cm.h`, `protocol_yfs.h`), and callback-management functions from `callback.c`. Integration role: entry point for fileserver-to-client RPCs on the callback connection.
Risks: unmarshalling is state-machine driven and allocates variable buffers from wire counts, so bounds checks like `AFSCBMAX`/`YFSCBMAX` are critical. Study notes: work functions usually finish the semantic action before replying, preserving callback coherency guarantees; YFS callback unmarshalling handles 64-bit vnode IDs separately from classic AFS.
