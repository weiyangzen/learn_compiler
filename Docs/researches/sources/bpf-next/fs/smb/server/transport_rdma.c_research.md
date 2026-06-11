# Research: sources/bpf-next/fs/smb/server/transport_rdma.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/transport_rdma.c`
- Purpose: SMB Direct/RDMA transport implementation and listener lifecycle.
- Important symbols/configuration: configurable initial transport parameters such as `smb_direct_receive_credit_max`, `smb_direct_max_send_size`, `smb_direct_max_read_write_size`; `struct smb_direct_transport` wraps `ksmbd_transport`; `alloc_transport()` creates a `ksmbd_conn`; transport ops implement stream I/O and RDMA read/write via `smbdirect_*`; `smb_direct_listen()` binds listeners on port 445 for IB/RoCE and 5445 for iWARP.
- Dependencies: `linux/smbdirect` APIs, connection allocation/handler loop, global connection table, server defaults from `transport_rdma.h`, and shared debug infrastructure.
- Integration role: data-plane alternative to TCP, exposing the same `ksmbd_transport_ops` abstraction to connection handling while using SMB Direct semantics underneath.
- Risks: transport parameter negotiation must stay within spec and device limits; listener setup is split by RDMA technology via port flags; freeing is two-stage (`shutdown` vs `release`); only RDMA connections use `get_smbd_max_read_write_size()`.
- Study notes: start with `ksmbd_rdma_init()` then `smb_direct_listen()` and `smb_direct_new_connection()`; compare its ops table with TCP to see the transport abstraction boundary.
