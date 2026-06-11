# Research: sources/bpf-next/net/rxrpc/af_rxrpc.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rxrpc/af_rxrpc.c`
- Purpose: AF_RXRPC socket family entrypoint. Implements socket creation, bind/connect/listen/send/shutdown/poll/release, kernel helper APIs, and subsystem init/exit.
- Important symbols/configuration: `rxrpc_proto`, `rxrpc_rpc_ops`, `rxrpc_family_ops`; module param `debug`; exported helpers include `rxrpc_kernel_lookup_peer()`, `rxrpc_kernel_begin_call()`, `rxrpc_kernel_shutdown_call()`, `rxrpc_kernel_check_life()`, and `rxrpc_kernel_set_notifications()`. `rxrpc_validate_address()` enforces `sockaddr_rxrpc` shape and underlying UDP transport family.
- Dependencies: large dependency surface on internal `ar-internal.h` helpers for peers, locals, calls, security, sysctls, queue management, and netns handling; also integrates with keyrings and generic socket/proto registration.
- Integration role: user/kernel API front door for RxRPC. It binds sockets to local endpoints, starts client calls, exposes server listen/backlog control, and wires the protocol into the kernel socket layer.
- Risks: socket state machine is strict (`RXRPC_UNBOUND`, `CLIENT_BOUND`, `SERVER_LISTENING`, etc.); several paths unlock the socket inside helper calls, so call-site assumptions must be precise; release path flushes workqueues and tears down calls/locals in a specific order.
- Study notes: `connect()` only stores a default destination, not a transport connection; `sendmsg()` auto-binds a local endpoint on first use; `listen()` only applies to service sockets with a nonzero service ID.
