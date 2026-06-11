# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/rc.c

Source group: `group-001984-8e81be651dfb`
Grouped report: `Docs/researches/groups/group-001984-8e81be651dfb_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/rc.c`
- Purpose: core RC transport engine for HFI1. It builds requester packets (`hfi1_make_rc_req`), responder packets (`make_rc_ack`, `hfi1_send_rc_ack`), processes ACK/NAK/read responses (`do_rc_ack`, `rc_rcv_resp`), handles retries/restarts (`reset_psn`, `hfi1_restart_rc`), and consumes incoming RC requests (`hfi1_rc_rcv`).
- Important symbols/state: `find_prev_entry()` walks the responder ACK queue; `qp->s_state` is overloaded with real opcodes plus restart sentinels; `qp->s_ack_state`, `s_tail_ack_queue`, `s_acked_ack_queue`, `s_num_rd_atomic`, `s_last_psn`, `s_sending_psn/hpsn` drive retry/completion ordering; TID RDMA paths are interleaved via `TID_OP(...)`, `tid_rdma_request`, and `pending_tid_*` counters.
- Dependencies: heavy coupling to `rdmavt` QP/SWQE state, HFI1 header builders from `ruc.c`, SDMA txreq plumbing, TID RDMA helpers, retry/RNR timers, MR/SGE lifetime helpers, and tracepoints. Locking is explicit: many paths require `qp->s_lock`, some temporarily drop it and take `r_lock`.
- Integration role: this is the RC datapath bridge between receive interrupt handling and the send engine. It decides when to emit inline ACKs vs queued responses, when to schedule send work, how PSNs advance across retransmit, and how RC semantics coexist with HFI1-specific TID RDMA extensions and congestion signals (`process_becn`).
- Risks/study notes: the file is state-machine dense and restart logic relies on sentinel `s_state` values that do not mean “currently sending that opcode”; ACK queue wrap and MR release rules matter; TID RDMA write/read branches diverge from vanilla RC in several places; `s_rdma_ack_cnt` and `RVT_S_RESP_PENDING` ordering is protected with barriers and is easy to break.
