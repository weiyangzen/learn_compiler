# Research: sources/bpf-next/include/uapi/linux/sctp.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/sctp.h`
- Purpose: very large SCTP sockets API header covering socket options, ancillary data, notifications, association/address/query structs, PR-SCTP, auth, reconfiguration, and stats.
- Important symbols/config: option IDs `SCTP_*`, assoc ID type `sctp_assoc_t`, send/recv cmsg structs (`sctp_sndinfo`, `sctp_rcvinfo`, etc.), notification union `sctp_notification`, and many per-feature structs (`sctp_paddrparams`, `sctp_status`, `sctp_info`, `sctp_assoc_stats`).
- Dependencies/integration: sits on top of `linux/socket.h`; used by `setsockopt`, `getsockopt`, `sendmsg`, `recvmsg`, and notification parsing.
- ABI details: many structs are packed/aligned for sockaddr storage embedding; extensible variable-length tails are used in auth keys, address lists, reset events, etc.
- Risks: this header mixes old and new APIs heavily; some fields/options are compatibility aliases or deprecated. Notification types and cmsg types must not be confused.
- Study notes: organize it mentally into groups: socket options, send/recv ancillary data, event notifications, association/address management, and statistics.
