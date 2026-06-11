# Research: sources/bpf-next/fs/dlm/midcomms.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/midcomms.c`
- Purpose: reliable messaging layer above `lowcomms`, adding sequencing, ACK/retransmit, version detection, and DLM-level FIN shutdown semantics.
- Important symbols: `struct midcomms_node`, `struct dlm_mhandle`; node flags `DLM_NODE_FLAG_*`; state machine `DLM_CLOSED`..`DLM_CLOSING`; receive paths `dlm_midcomms_receive_buffer_3_1/3_2()`.
- Dependencies: `lowcomms` for transport send/resend/close/startup, `memory` for mhandle cache, `dlm_receive_buffer()` in higher layers, tracepoints, debugfs helpers, config constants.
- Integration role: wraps 3.2 messages in `struct dlm_opts` with sequence numbers, keeps unacked sends in `send_queue`, and replays them after lowcomms reconnect/error callbacks.
- Risks: concurrency is nontrivial across SRCU, RCU, send queue spinlocks, and shutdown waitqueues; version detection depends on early RCOM traffic; 3.1 nodes bypass reliability features and shutdown state handling.
- Study notes: ACK batching thresholds (`DLM_SEND_ACK_BACK_MSG_THRESHOLD`, `DLM_RECV_ACK_BACK_MSG_THRESHOLD`) reduce chatter; `midcomms_close()` is the hard-fence path that drops queued messages after removing the node.
