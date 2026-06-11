# Research: sources/bpf-next/drivers/net/arcnet/arcnet.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/arcnet.c`
- **Purpose:** ARCNET core driver: protocol map management, generic netdevice setup, open/close, TX path, interrupt handler, RX dispatch, LED trigger support, and shared buffer management.
- **Important symbols:** Global protocol maps `arc_proto_map`, `arc_proto_default`, `arc_bcast_proto`, `arc_raw_proto`; `alloc_arcdev/free_arcdev`; `arcnet_open/close/send_packet/timeout/interrupt`; internal helpers `get_arcbuf`, `release_arcbuf`, `go_tx`, `arcnet_rx`.
- **Dependencies:** `arcdevice.h`, COM9026 definitions, netdevice core, timers, workqueues, LED triggers, module refcounting.
- **Integration role:** Hardware drivers provide low-level `hw` ops and register devices using `alloc_arcdev`; protocol modules register `ArcProto` instances that this file invokes for build/RX/TX continuation/ack.
- **Risks:** Concurrency is hand-managed with spinlocks plus an atomic buffer lock; comments note assumptions about IRQ context and queue ownership. Interrupt handling is dense and mixes TX/RX/reconfiguration/reset paths. The protocol default can be mutated by whichever protocol module loads last, so runtime behavior depends on module ordering.
- **Study notes:** Read this file together with `arcdevice.h`; the core architecture is “hardware backend + protocol plugin” rather than one monolithic driver.
