# Research: sources/bpf-next/drivers/scsi/iscsi_tcp.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/iscsi_tcp.c`
- Purpose: software iSCSI initiator transport over TCP, covering socket callback hookup, RX/TX datapath, session/connection lifecycle, and transport registration.
- Important symbols: RX path `iscsi_sw_tcp_recv()`, `iscsi_sw_tcp_data_ready()`, `iscsi_sw_tcp_recv_data_work()`; TX path `iscsi_sw_tcp_xmit_segment()`, `iscsi_sw_tcp_xmit()`, `iscsi_sw_tcp_pdu_xmit()`; lifecycle hooks `iscsi_sw_tcp_conn_bind()`, `*_create()`, `*_stop()`, `*_destroy()`, `iscsi_sw_tcp_session_create()`; transport table `iscsi_sw_tcp_transport`.
- Dependencies: libiscsi/libiscsi_tcp, kernel sockets/TCP (`tcp_read_sock`, `sock_sendmsg`, socket callbacks), SCSI host/session helpers, tracepoints, and module params `max_lun`, `recv_from_iscsi_q`, `debug_iscsi_tcp`.
- Integration role: registers an `iscsi_transport` named `"tcp"` and a `Scsi_Host` template; binds userspace-provided TCP sockets to libiscsi connections; translates libiscsi task/PDU abstractions into scatterlist or linear socket sends and incremental skb parsing on receive.
- Risks: callback replacement/restoration on `sk` is concurrency-sensitive; RX may run in softirq or queued work depending on `recv_from_iscsi_q`; `iscsi_sw_tcp_xmit_qlen()` returns `segment->total_copied - segment->total_size`, which is only sensible if negative/nonzero semantics are expected by callers and is worth double-checking.
- Study notes: header/data digests are appended/prepared in software; stable writes are advertised when data digesting is enabled; socket binding sets `sk_allocation = GFP_ATOMIC`, disables linger, and enables memalloc behavior for forward progress under memory pressure.
