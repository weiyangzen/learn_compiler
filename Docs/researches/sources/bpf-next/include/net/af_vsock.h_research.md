# Research: sources/bpf-next/include/net/af_vsock.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/af_vsock.h`
- Purpose: core internal header for AF_VSOCK sockets. It defines `struct vsock_sock`, the transport vtable `struct vsock_transport`, global bind/connection tables, namespace-mode helpers, and prototypes for core socket/transport glue.
- Important symbols: `VSOCK_HASH_SIZE`, `vsock_bind_table`, `vsock_connected_table`, `vsock_table_lock`; `vsock_sk()`/`sk_vsock()` casts; `struct vsock_sock` fields for local/remote `sockaddr_vm`, pending/accept queues, delayed works, peer shutdown state, buffer sizing, and transport-private `trans`.
- Transport contract: `struct vsock_transport` splits behavior by DGRAM/STREAM/SEQPACKET plus notification hooks, shutdown, CID routing, skb reading, and zero-copy capability. `vsock_core_register()`/`vsock_core_unregister()` suggest pluggable backends.
- Dependencies/integration: pulls in core socket types, workqueues, `netns/vsock.h`, UAPI `vm_sockets.h`, and `vsock_addr.h`. Namespace helpers (`vsock_net_mode*`) tie socket reachability to per-netns state.
- Risks/study notes: concurrency is central. Comments explicitly mark fields that must not change after create/destruct or require `lock_sock(sk)` / `vsock_table_lock`. Pending/accept queue semantics and namespace-mode checks are worth tracing in `net/vmw_vsock/af_vsock.c`.
