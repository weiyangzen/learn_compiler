# Research: sources/bpf-next/include/net/af_rxrpc.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/af_rxrpc.h`
- Purpose: kernel service API for in-kernel users of AF_RXRPC, such as filesystems needing authenticated RPC calls.
- Important symbols: interruptibility and OOB enums, `rxrpc_debug_id`, `struct rxrpc_kernel_ops`, notification callback typedefs, and a broad API surface for beginning/sending/receiving/aborting/shutting down calls, peer lookup, OOB challenge handling, and socket security configuration.
- Dependencies: RxRPC UAPI/types, keyrings, sockets, peers/calls as opaque kernel objects, and Kerberos-related challenge helpers.
- Integration role: exposes RxRPC as an in-kernel RPC substrate with callbacks for new-call delivery and OOB security events, plus utilities for peer metadata and service security.
- Risks: call lifetime is explicit and multi-stage (`begin_call`, send/recv, abort/shutdown, `put_call`), and the API mixes synchronous data plane operations with asynchronous notifications and security challenges.
- Study notes: the OOB challenge helpers (`rxkad_*`, `rxgk_*`) show that security negotiation is a first-class part of the interface, not just hidden transport state.
