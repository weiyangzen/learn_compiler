# Research: sources/bpf-next/net/sunrpc/svcsock.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/svcsock.c`
Purpose: server-side SUNRPC socket transport implementation for UDP and TCP, including listener setup, recv/send paths, socket callback wiring, buffer sizing, and optional TLS handshake handling on TCP.

Important symbols/configuration:
- `svc_udp_ops` / `svc_tcp_ops`, `svc_udp_class` / `svc_tcp_class`: transport vtables and registration metadata consumed by `svc_reg_xprt_class`.
- `svc_setup_socket`, `svc_create_socket`, `svc_addsock`: entry points that bind kernel sockets into `svc_sock` / `svc_xprt`.
- UDP path: `svc_udp_recvfrom`, `svc_udp_sendto`, ancillary packet info via `svc_set_cmsg_data`, `svc_udp_get_dest_address*`.
- TCP path: `svc_tcp_recvfrom`, `svc_tcp_sendto`, record-marker parsing via `svc_tcp_read_marker`, fragment persistence via `svc_tcp_save_pages` / `svc_tcp_restore_pages`.
- TLS hooks: `svc_tcp_handshake`, `svc_tcp_handshake_done`, `svc_tcp_sock_process_cmsg`, `svc_tcp_sock_recv_cmsg`.
- Socket callbacks: `svc_data_ready`, `svc_write_space`, `svc_tcp_listen_data_ready`, `svc_tcp_state_change`.

Dependencies/integration role:
- Sits between kernel sockets (`sock_recvmsg`, `kernel_accept`, `kernel_bind`, `kernel_listen`) and SUNRPC service core (`svc_xprt_enqueue`, `svc_xprt_received`, `svc_xprt_deferred_close`, `svc_register`).
- Uses XDR buffer/page helpers (`xdr_buf_to_bvec`, `rq_pages`, `rq_bvec`) and backchannel lookup via `xprt_lookup_rqst`.
- Integrates with kernel TLS (`tls_server_hello_x509`, `tls_get_record_type`, `tls_handshake_cancel`) and tracing (`trace_svcsock_*`, `trace_svc_tls_*`).

Risks:
- Heavy callback/state coupling around `sk_user_data`, barriers (`wmb`/`rmb`), and flag bits means races are a primary correctness risk.
- TCP partial-fragment state (`sk_tcplen`, `sk_datalen`, `sk_pages`) is subtle; leaks or double-frees would likely surface during close/error paths.
- UDP fast path sometimes uses skb data in place and sometimes copies; lifetime depends on `rq_xprt_ctxt`.
- TLS alert/cmsg handling can suppress records or convert them into disconnect/`-EAGAIN`, so handshake/data ordering matters.

Study notes:
- Read `svc_setup_socket` first, then trace per-protocol init (`svc_udp_init`, `svc_tcp_init`) and recv/send vtables.
- For TCP, track state transitions through marker read -> page restore -> payload read -> callback-reply fast path.
- For teardown, compare `svc_sock_detach`, `svc_tcp_sock_detach`, and `svc_sock_free`.
