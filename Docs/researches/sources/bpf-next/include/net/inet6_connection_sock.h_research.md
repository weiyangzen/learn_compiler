# Research: sources/bpf-next/include/net/inet6_connection_sock.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet6_connection_sock.h`
- Purpose: IPv6-specific helpers for connection-oriented INET sockets.
- Important symbols: route helpers for socket/request paths and `inet6_csk_xmit()`.
- Dependencies/integration: sits on top of generic `inet_connection_sock` logic, `flowi6`, request sockets, and dst entries.
- Risks/study notes: this header is only an API seam; behavior lives elsewhere and should be studied alongside IPv6 TCP/transport routing code.
