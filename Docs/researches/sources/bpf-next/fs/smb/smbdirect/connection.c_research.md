# Research: sources/bpf-next/fs/smb/smbdirect/connection.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/connection.c`
- Purpose: shared connection runtime for QP/CQ setup, buffer pools, send/receive credit management, reassembly, keepalive, data transfer send/recv, and iov_iter-to-SGE mapping.
- Important symbols/configuration: `smbdirect_connection_create_qp()`, `..._create_mem_pools()`, `..._post_send_wr()`, `..._recv_io_done()`, `..._recvmsg()`, `..._send_iter()`, `..._grant_recv_credits()`, `..._idle_timer_work()`, `smbdirect_map_sges_from_iter()`. QP sizing derives from `send_credit_target`, `recv_credit_max`, RDMA context count, and device limits.
- Dependencies: RDMA CM/verbs, DMA mapping, waitqueues/workqueues, `folio_queue` iterator support, `socket.h` state and structs, negotiated PDU layout from `pdu.h`.
- Integration role: this is the transport core used by both connect and accept paths once a socket exists. It translates negotiated protocol parameters into concrete QP, pool, and credit behavior and provides the steady-state data plane after negotiation.
- Risks: concurrency is dense: free lists, reassembly queues, pending send counts, and credit counters interact across CQ callbacks and workqueues; several lockless reads rely on `virt_wmb()/virt_rmb()` ordering; receive parsing and reassembly are fragile around partial packets and queue bookkeeping.
- Study notes: the credit model has three send-side counters (`bcredits`, `lcredits`, peer `credits`) plus receive-side `target/available/count`; keepalive piggybacks on empty `smbdirect_data_transfer` messages with `SMBDIRECT_FLAG_RESPONSE_REQUESTED`.
