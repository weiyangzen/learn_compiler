# Research: sources/bpf-next/net/phonet/datagram.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/datagram.c`
Purpose: datagram (`PN_PROTO_PHONET`) socket protocol implementation for Phonet/ISI traffic.

Important symbols/configuration:
- `pn_proto` wires socket operations: close, ioctl, init, sendmsg, recvmsg, backlog receive, hash/unhash, port allocation.
- `pn_sendmsg()` allocates an skb, copies payload, and hands off to `pn_skb_send()`.
- `pn_recvmsg()` dequeues and copies one datagram, returning source `sockaddr_pn`.
- `pn_ioctl()` supports queue-length query and resource bind/unbind ioctls (`SIOCPNADDRESOURCE`, `SIOCPNDELRESOURCE`).
- `isi_register()` / `isi_unregister()` register the datagram protocol under `PN_PROTO_PHONET`.

Dependencies:
- Uses generic Phonet socket helpers from `socket.c` and transmit helper `pn_skb_send()` from `af_phonet.c`.

Integration role:
- Implements the default Phonet datagram transport selected by `pn_socket_create()` when `SOCK_DGRAM` uses protocol `0`.

Risks:
- Minimal logic here; most correctness depends on shared Phonet send/receive and socket hashing code.
- Resource ioctl behavior is namespace/capability-sensitive through underlying helpers.

Study notes:
- This is the simplest Phonet protocol file and a good entry point before reading `pep.c`.
