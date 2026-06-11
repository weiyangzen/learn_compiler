# Research: sources/bpf-next/net/qrtr/ns.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/ns.c`
- Purpose: in-kernel QRTR nameservice/controller. It owns a kernel AF_QIPCRTR control socket, tracks nodes/servers/lookups, and reacts to QRTR control packets like hello, bye, new-server, and lookup operations.
- Important symbols: global `qrtr_ns` state, `struct qrtr_node`/`struct qrtr_server`/`struct qrtr_lookup`, dispatcher `qrtr_ns_worker()`, and control handlers such as `ctrl_cmd_new_server()` and `ctrl_cmd_del_client()`.
- Dependencies: AF_QIPCRTR socket operations from `af_qrtr.c`, xarray node storage, workqueue delivery, and tracepoints from `trace/events/qrtr.h`.
- Integration role: service discovery plane layered on top of the core router. Other QRTR peers announce services through control messages, and local observers register lookups here.
- Risks and study notes: hard caps (`QRTR_NS_MAX_*`) constrain node/server/lookup counts; many handlers trust packet origin rules and reject spoofed local/remote combinations; module refcount manipulation in `qrtr_ns_init()`/`qrtr_ns_remove()` is unusual and worth close review because the nameservice socket is self-hosted inside the module.
