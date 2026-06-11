# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.c

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.c`
- Purpose: connection-management and receive-side CPL handling for `chtls`.
- Important symbols: `new_state[]` drives close transitions; `chtls_listen_start()`/`chtls_listen_stop()` manage offloaded listeners and STIDs; `chtls_pass_accept_req()` and `chtls_pass_establish()` implement passive-open creation; `chtls_recv_data()`, `chtls_recv_pdu()`, and `chtls_rx_hdr()` move plain/TLS payload into socket queues; `chtls_conn_cpl()` handles close/abort CPLs; `chtls_handlers[]` maps CPL opcodes to handlers.
- Dependencies: Linux socket/request_sock/TCP internals, routing and neighbor lookup, IPv4/IPv6 helpers, CXGB4 TID/STID/listener creation APIs, and the `chtls` private state model.
- Integration role: this is the main control-plane dispatcher beneath `chtls_main.c`’s ULD RX hook; it also overrides socket close/disconnect/shutdown semantics for offloaded sockets.
- Risks: many lifetime paths combine backlog delivery, listener teardown, orphaning, and TID/STID cleanup; `passive_reap_next` is reused for multiple meanings across child sockets; the code is sensitive to `sock_owned_by_user()` branching and delayed backlog execution.
- Study notes: follow the passive-open path in order: `PASS_ACCEPT_REQ` builds a child socket, `PASS_ACCEPT_RPL` sends hardware acceptance, `PASS_ESTABLISH` finishes TCP state and attaches the child to the parent accept queue.
