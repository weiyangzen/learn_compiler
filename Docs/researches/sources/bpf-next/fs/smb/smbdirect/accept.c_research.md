# Research: sources/bpf-next/fs/smb/smbdirect/accept.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/accept.c`
- Purpose: server-side SMB Direct accept path, covering RDMA `CONNECT_REQUEST`, initial queue/mempool setup, SMB Direct negotiate request parsing, and transition from listener-pending socket to usable connected socket.
- Important symbols/configuration: `smbdirect_accept_connect_request()`, `smbdirect_accept_init_params()`, `smbdirect_accept_negotiate_recv_done()/..._work()`, `smbdirect_accept_negotiate_finish()`, `smbdirect_socket_accept()`. State gates use `SMBDIRECT_SOCKET_*` and `SMBDIRECT_EXPECT_*`; keepalive/timers switch from negotiate timeout to normal keepalive interval.
- Dependencies: RDMA CM/verbs (`rdma_accept`, CQ callbacks, DMA sync/map), local helpers from `connection.c` and `socket.c`, SMB status codes from `smb2status.h`, wire structs from `pdu.h`.
- Integration role: this is the server mirror of `connect.c`. It creates the QP/pools, posts the first receive for `smbdirect_negotiate_req`, handles early receive-before-`ESTABLISHED` races, validates peer negotiation values, and either queues the child socket on the listener’s ready list or sends the negotiate response immediately for non-listener cases.
- Risks: heavy dependence on exact state sequencing and workqueue ordering; several cleanup paths intentionally rely on `ib_drain_qp()` completing CQ callbacks to release `recv_io`; the code briefly reads `recv_io->packet` after returning the buffer to the free list, relying on refill not reusing it before later repost.
- Study notes: track the accept lifecycle as `LISTENING -> CONNECT_REQUEST -> RDMA_CONNECT_RUNNING -> NEGOTIATE_* -> CONNECTED`; the listener defers credit-granting until `smbdirect_socket_accept()` so userspace/kernel caller receives a logically connected socket only after explicit accept.
