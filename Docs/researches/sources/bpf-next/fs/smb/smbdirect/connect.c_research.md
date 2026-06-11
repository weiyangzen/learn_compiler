# Research: sources/bpf-next/fs/smb/smbdirect/connect.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/connect.c`
- Purpose: client-side SMB Direct connection state machine from address resolution through RDMA connect and SMB Direct negotiate request/response exchange.
- Important symbols/configuration: `smbdirect_connect()`, `smbdirect_connect_resolve_addr()`, `smbdirect_connect_rdma_connect()`, `smbdirect_connect_negotiate_start()`, `smbdirect_connect_negotiate_recv_work()`, `smbdirect_connect_sync()`. Uses per-phase timeouts from `smbdirect_socket_parameters`.
- Dependencies: RDMA CM address/route/connect APIs, queue/mempool helpers from `connection.c`, SMB status constants, wire structs from `pdu.h`.
- Integration role: drives the client half of the same protocol implemented in `accept.c`. After `RDMA_CM_EVENT_ESTABLISHED`, it normalizes iWARP vs non-iWARP resource reporting, negotiates RDMA depths, sends `smbdirect_negotiate_req`, validates `smbdirect_negotiate_resp`, creates the MR pool, and finally hands off to `smbdirect_connection_negotiation_done()`.
- Risks: asynchronous state transitions are strict and unexpected events force disconnect; `post_recv_io` success intentionally transfers cleanup responsibility to disconnect paths; negotiation validation is defensive but any mismatch ends in teardown rather than downgrade/retry.
- Study notes: compare its negotiate validation rules with `accept.c`; the client adjusts local `max_recv_size`, `max_send_size`, `max_read_write_size`, and granted credits based on the peer’s response.
