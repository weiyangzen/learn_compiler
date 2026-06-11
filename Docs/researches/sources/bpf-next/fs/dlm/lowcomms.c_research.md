# Research: sources/bpf-next/fs/dlm/lowcomms.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/lowcomms.c`
- Purpose: lowest DLM transport layer. Owns socket lifecycle, listen/accept/connect, async send/receive workqueues, per-node buffering, and handoff to `midcomms` via `dlm_validate_incoming_buffer()` and `dlm_process_incoming_buffer()`.
- Important symbols: `struct connection`, `struct writequeue_entry`, `struct dlm_msg`, `struct dlm_proto_ops`; flags `CF_*`; workqueues `io_workqueue`/`process_workqueue`; TCP/SCTP ops tables `dlm_tcp_ops`/`dlm_sctp_ops`.
- Dependencies: kernel socket APIs, SCTP/TCP helpers, `dlm_config` (`ci_protocol`, `ci_tcp_port`, `ci_buffer_size`, `ci_mark`), memory allocators from `memory.c`, resend hook `dlm_midcomms_unack_msg_resend()`.
- Integration role: `dlm_lowcomms_new_msg()` allocates send buffers for upper layers; `receive_from_sock()` validates framing then queues buffers into `processqueue`; startup/shutdown are called by `midcomms`.
- Risks: complex lifetime/locking around `sock_lock`, `writequeue_lock`, SRCU, and `othercon` crossover sockets; partial-send handling intentionally drops dirty head entries on disconnect; receive-side backpressure relies on `processqueue_count` thresholds and can stall on bursts.
- Study notes: transport selection is cluster-wide; SCTP uses multi-address rotation and full-duplex shutdown, TCP uses only the first local address and half-close semantics.
