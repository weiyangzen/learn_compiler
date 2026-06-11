# Research: sources/bpf-next/drivers/xen/pvcalls-back.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/pvcalls-back.c`
- Purpose: Xen PV Calls backend driver, translating frontend ring requests into real kernel socket operations for AF_INET/TCP stream sockets.
- Important symbols/configuration: per-frontend state is `struct pvcalls_fedata`; active connections use `struct sock_mapping`; passive/listening sockets use `struct sockpass_mapping`; `PVCALLS_VERSIONS` and `MAX_RING_ORDER` define xenbus protocol negotiation.
- Dependencies/integration: uses XenBus state transitions, grant-ring mapping, interdomain event channels, Linux socket internals (`inet_recvmsg`, `inet_sendmsg`, `inet_accept`, `inet_listen`), workqueues, radix trees, and callback hooks into `sk_data_ready`.
- Risks: concurrency is the main hazard. Active I/O is split between IRQ handlers and ordered workqueues with atomics (`read`, `write`, `io`, `release`, `eoi`), and passive sockets allow only one concurrent accept/poll request. Error cleanup is nontrivial because ring mappings, IRQ bindings, workqueues, and socket callback overrides must all unwind cleanly.
- Study notes: request handling is centralized in `pvcalls_back_work()` and `pvcalls_back_handle_cmd()`. `backend_connect()` maps the shared command ring, while `pvcalls_new_active_socket()` maps per-connection data rings and installs socket callbacks that drive backend-to-frontend notification.
