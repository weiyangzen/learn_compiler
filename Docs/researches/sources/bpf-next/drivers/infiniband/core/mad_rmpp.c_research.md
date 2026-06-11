# Research: sources/bpf-next/drivers/infiniband/core/mad_rmpp.c

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/mad_rmpp.c`
- Purpose: RMPP segmentation/reassembly engine layered on top of MAD send/receive paths.
- Important symbols/config:
  - Internal receive tracker `struct mad_rmpp_recv` stores reassembly state, timeout/cleanup work, AH for ACK/NACK replies, and tuple keys (`tid`, `src_qp`, `slid`, class/version/method).
  - Exported hooks used by `mad.c`: `ib_process_rmpp_recv_wc`, `ib_send_rmpp_mad`, `ib_process_rmpp_send_wc`, `ib_retry_rmpp`, `ib_cancel_rmpp_recvs`, `ib_rmpp_send_handler`.
  - RMPP state enums/results distinguish handled, consumed, internal control messages, and unhandled traffic.
- Dependencies:
  - Depends on `mad_priv.h` private queue/agent types and `mad_rmpp.h` result codes.
  - Uses AH creation/destruction helpers and `ib_post_send_mad`/`ib_create_send_mad` for ACK/ABORT traffic.
- Integration role:
  - For receive: intercepts active RMPP MADs, reassembles multi-segment messages, and only returns a completed `ib_mad_recv_wc` to upper layers once whole payload is available.
  - For send: segments active RMPP data transfers, interprets ACK/STOP/ABORT control frames, advances windowing, and retries from the last ACKed segment.
- Risks:
  - Reassembly correctness depends on list ordering and `seg_num`/window tracking; duplicate/out-of-window segments are dropped or NACKed.
  - Timeout constants are fixed heuristics (`40s` receive timeout, `10s` cleanup, `2s` ACK wait cap) rather than dynamically derived from path lifetime.
  - `find_rmpp_recv()` keys on TID/QP/LID/class/version/method, but not GRH/GID, so behavior assumes those fields sufficiently identify an RMPP stream in this layer.
- Study notes:
  - `start_rmpp()` and `continue_rmpp()` are the main receive entry points; `send_next_seg()` and `process_rmpp_ack()` are the send-side core.
  - Directed service RMPP completion includes a DS ACK exchange even when no application response is expected.
