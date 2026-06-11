# Research: sources/bpf-next/net/sunrpc/xprtsock.c

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/sunrpc/xprtsock.c`
- Purpose: client-side SUNRPC socket transport implementation for AF_LOCAL, UDP, TCP, TCP+TLS, plus TCP backchannel support.
- Important symbols: transport classes (`xs_local_transport`, `xs_udp_transport`, `xs_tcp_transport`, `xs_tcp_tls_transport`, `xs_bc_tcp_transport`), send paths (`xs_local_send_request`, `xs_udp_send_request`, `xs_tcp_send_request`), receive paths (`xs_read_stream*`, `xs_udp_data_receive`), connect/setup paths (`xs_*_setup_socket`, `xs_connect`), callback plumbing (`xs_data_ready`, `xs_tcp_state_change`, `xs_write_space`, `xs_error_report`), and per-transport `rpc_xprt_ops`.
- Configuration/tunables: sysctls/module params for UDP/TCP slot tables, reserved port range, and TCP FIN timeout; fixed reconnect/idle/TLS-handshake timeouts (`XS_*_TO`). `CONFIG_SUNRPC_BACKCHANNEL` and `CONFIG_SUNRPC_SWAP` gate substantial behavior.
- Dependencies: generic SUNRPC client core, socket/TCP/UDP stacks, kernel TLS/handshake support, net namespaces, tracepoints, and backchannel service-side types.
- Integration role: this is the default non-RDMA RPC transport backend. It wires `rpc_xprt` into kernel sockets, handles RPC record marking on streams, manages congestion/backoff, does address formatting for user-visible stats, and exposes transport registration entry points via `init_socket_xprt`/`cleanup_socket_xprt`.
- Risks: heavy concurrency around socket callbacks, workqueues, `recv_mutex`, and `xprt` state bits; partial stream sends force disconnect semantics; TLS adds a two-layer transport handoff and temporary `IGNORE_RECV` mode; reserved-port binding loops and source-port reuse behavior are subtle. Good study targets are `xs_read_stream`, `xs_tcp_setup_socket`, `xs_error_handle`, and the `rpc_xprt_ops` tables.
