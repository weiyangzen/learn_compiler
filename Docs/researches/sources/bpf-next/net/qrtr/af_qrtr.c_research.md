# Research: sources/bpf-next/net/qrtr/af_qrtr.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/af_qrtr.c`
- Purpose: implements the AF_QIPCRTR socket family, QRTR node/port registries, packet parsing/formatting for v1/v2 headers, local/broadcast/remote routing, and per-destination TX flow control.
- Important symbols: `struct qrtr_node` models an endpoint plus TX-flow state; `struct qrtr_sock` is the socket-private state; `qrtr_endpoint_post()` parses incoming transport frames and dispatches to sockets; `qrtr_node_enqueue()`, `qrtr_local_enqueue()`, and `qrtr_bcast_enqueue()` send toward remote, local, or all endpoints.
- Dependencies: Linux socket core, xarray/radix tree storage, endpoint callbacks from `qrtr.h`, nameservice init/remove from `ns.c`, and QRTR protocol constants from `<linux/qrtr.h>`.
- Integration role: central QRTR router. Transport drivers register `qrtr_endpoint`s here, userspace uses AF_QIPCRTR sockets here, and nameservice traffic rides the same routing primitives.
- Risks and study notes: several lifetimes are intertwined via RCU, krefs, and explicit wakeups; flow control uses `confirm_rx` plus `QRTR_TYPE_RESUME_TX` and can stall senders if confirm handling breaks; packet ABI supports both header formats, including special handling for legacy control port values.
