# Research: sources/bpf-next/net/nfc/llcp_sock.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/llcp_sock.c`
- Purpose: socket-layer implementation for LLCP stream/seqpacket/datagram/raw sockets.
- Important symbols: protocol registration `llcp_sock_proto` / `llcp_nfc_proto`; bind/connect/listen/accept/release/sendmsg/recvmsg/poll ops; socket allocation/free/destructor; setsockopt/getsockopt for MIUX/RW/remote link info; accept queue helpers.
- Dependencies: builds on `nfc_llcp_local`, LLCP core SAP allocation/lookups, Linux `struct sock` lifecycle, and outbound helpers from `llcp_commands.c`.
- Integration role: exposes LLCP to user space through the NFC socket family, translating socket semantics into LLCP SAP/service-name/session behavior.
- Risks: ownership is intricate around `dev`, `local`, and `reserved_ssap`; release sends disconnects but completion is asynchronous; `recvmsg` partially consumes queued SKBs for several socket types; raw sockets are receive-only here and require `CAP_NET_RAW`.
- Study notes: `llcp_sock_connect()` is the main active-open path, while `nfc_llcp_recv_connect()` in `llcp_core.c` is the passive-open counterpart.
