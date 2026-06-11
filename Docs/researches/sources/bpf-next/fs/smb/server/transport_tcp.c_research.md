# Research: sources/bpf-next/fs/smb/server/transport_tcp.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/transport_tcp.c`
- Purpose: TCP listener, accept loop, per-interface binding, and socket-backed `ksmbd_transport` implementation.
- Important symbols/configuration: `struct interface` tracks bound netdev listeners and state; `struct tcp_transport` wraps socket and reusable iovec storage; `ksmbd_kthread_fn()` accepts connections and enforces `server_conf.max_connections` and `max_ip_connections`; `create_socket()` binds IPv6 dual-stack or falls back to IPv4, optionally with `SO_BINDTODEVICE`; `ksmbd_tcp_readv()` handles partial reads/retries/freezer interaction; notifier `ksmbd_netdev_event()` reacts to interface up/down events.
- Dependencies: kernel socket APIs, global `conn_list`, `ksmbd_conn_handler_loop`, share/server config, auth/connection headers, and transport abstraction types.
- Integration role: primary network ingress for SMB over TCP, turning accepted sockets into `ksmbd_conn` workers and tracking interface-specific listeners.
- Risks: interface binding behavior depends on startup-provided interface list vs `bind_additional_ifaces`; accept loop uses destination address fields for per-IP connection limiting; teardown must coordinate socket shutdown and kthread stop cleanly.
- Study notes: follow `ksmbd_tcp_set_interfaces()` -> notifier events -> `create_socket()` -> `ksmbd_tcp_new_connection()`; compare TCP read retry semantics with RDMA’s direct message APIs.
