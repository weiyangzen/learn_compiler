# Research: sources/bpf-next/net/ceph/osd_client.c

Source group: `group-004045-e3b09b21bd0e`
Grouped report: `Docs/researches/groups/group-004045-e3b09b21bd0e_research.md`

## `sources/bpf-next/net/ceph/osd_client.c`
Purpose: core libceph OSD client engine. It builds OSD requests/messages, maps objects to PG/OSD targets, maintains live OSD sessions, resends on map/connection changes, handles replies/backoff/watch-notify, and owns request/linger lifecycles.

Important symbols/configuration: `ceph_osdc_alloc_request`, `ceph_osdc_alloc_messages`, `ceph_osdc_new_request`, `osd_req_op_*` initializers, `calc_target`, `send_request`, `handle_reply`, `ceph_osdc_handle_map`, linger/watch helpers, backoff decoding, sparse-read state machine, and `osd_con_ops`. `CONFIG_BLOCK` gates BIO support. Memory paths split between slab, flex alloc, mempool, and message pools.

Dependencies: heavy use of Ceph protocol/helpers from `osdmap`, messenger/auth/decode, pagelist/pagevec, string refs, and striper layout mapping. Integrates with monitor subscriptions via `ceph_monc_*`, authentication via `ceph_auth_*`, and messenger callbacks through `struct ceph_connection_operations`.

Integration role: this is the transport/control-plane bridge between higher Ceph clients and OSD daemons. It translates logical object/file ops into encoded `MOSDOp` traffic, tracks in-flight work per OSD, reacts to `OSD_MAP`, `OSD_BACKOFF`, `WATCH_NOTIFY`, and enforces cluster state like FULL/PAUSE/barrier semantics.

Risks: locking is intricate (`osdc->lock`, `osd->lock`, request rbtrees, linger mutexes) and correctness depends on exact ordering; resend/redirect/retry logic is stateful and easy to regress; message sizing/encoding must stay aligned with protocol versions; sparse-read and backoff paths have nontrivial ownership transfer; many `BUG_ON/WARN_ON` checks imply invariant-sensitive code rather than graceful recovery.

Study notes: follow the request lifecycle first (`alloc -> op init -> alloc_messages -> start/submit -> send -> reply/abort -> finish/release`). Then study target calculation (`calc_target`) together with `osdmap.c`, and only after that review linger/watch/backoff and sparse-read receive handling.
