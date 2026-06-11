# Research: sources/bpf-next/include/linux/sunrpc/xprtsock.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/xprtsock.h`
Purpose: client socket transport private state and init/cleanup declarations. Important symbols/config: `struct sock_xprt` extends `rpc_xprt` with socket/file pointers, TCP receive/transmit cursors, reconnect/error/recv workers, handshake completion, source-address tracking, UDP buffer sizing, saved socket callbacks, and `XPRT_SOCK_*` state bits. Dependencies/integration: concrete implementation of `rpc_xprt` for TCP/UDP/TLS-like socket transports. Risks/study notes: multiple worker paths coordinate through bitflags and completions; callback swapping with the underlying socket stack is teardown-sensitive; reserved-port defaults define client bind behavior.
