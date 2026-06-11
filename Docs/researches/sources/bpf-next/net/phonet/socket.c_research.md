# Research: sources/bpf-next/net/phonet/socket.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/socket.c`
Purpose: shared socket-layer machinery for Phonet protocols: release/bind/connect/accept/getname/poll/ioctl, port allocation, socket hashing, resource binding, and proc reporting.

Important symbols/configuration:
- `pnsocks` is a 16-bucket hash over local object IDs; `pn_sock_hash()` / `pn_sock_unhash()` manage membership.
- `pn_find_sock_by_sa()` and `pn_deliver_sock_broadcast()` are core receive-demux helpers.
- `pn_socket_bind()`, `pn_socket_connect()`, `pn_socket_accept()`, `pn_socket_listen()`, `pn_socket_sendmsg()` provide generic socket-family behaviors atop protocol-specific `struct proto` callbacks.
- `pn_sock_get_port()` allocates local ports within the sysctl-configured dynamic range.
- `pnres` plus `pn_sock_bind_res()` / `pn_sock_unbind_res()` implement global resource-to-socket binding for `init_net`.
- `phonet_dgram_ops` and `phonet_stream_ops` expose the user-visible socket ops tables.

Dependencies:
- Uses address helpers from `pn_dev.c`, sysctl range from `sysctl.c`, and PEP-specific fields in `struct pep_sock` for poll behavior.

Integration role:
- Common substrate used by both datagram and pipe Phonet protocols.

Risks:
- `pn_socket_autobind()` contains a deliberate comment about distinguishing “already bound” from other `-EINVAL` cases; that path is historically fragile.
- Resource binding is restricted to `init_net`, unlike object/port lookup which is per-netns.
- `pn_socket_poll()` assumes `pep_sock` layout for all stream sockets.

Study notes:
- Read this before protocol-specific files; it defines the shared object/resource addressing model.
