# Research: sources/bpf-next/net/sctp/outqueue.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/outqueue.c`
Purpose: association-level outbound queueing, retransmission scheduling, control/data flush ordering, SACK processing, PR-SCTP abandonment, and transport/cwnd-aware send selection.

- Queue structure is initialized by `sctp_outq_init()`. It maintains unsent data, control chunks, retransmit queue, sacked queue, abandoned queue, and scheduler state.
- `sctp_outq_tail()` classifies incoming chunks into data vs control queues and flushes immediately unless corked.
- `sctp_outq_flush()` is the top-level send engine. It first sends control chunks (`sctp_outq_flush_ctrl()`), then retransmissions (`sctp_outq_flush_rtx()` / `__sctp_outq_flush_rtx()`), then new DATA (`sctp_outq_flush_data()`), and finally transmits any per-transport assembled packets (`sctp_outq_flush_transports()`).
- `sctp_outq_select_transport()` chooses the transport for each chunk, honoring explicit chunk transport, ASCONF/heartbeat exceptions, and active-path fallback.
- Retransmission logic: `sctp_retransmit_mark()` moves eligible DATA from transmitted queues into the retransmit queue, updating rwnd/outstanding bytes/RTT state; `sctp_retransmit()` lowers cwnd as appropriate and may trigger FWD-TSN generation for PR-SCTP.
- SACK processing is centered in `sctp_outq_sack()`, `sctp_check_transmitted()`, `sctp_mark_missing()`, and `sctp_acked()`. These free cumulatively acked data, track gap-acked/newly-acked TSNs, restart/stop T3 timers, update rwnd/unack_data, drive fast retransmit, and implement SFR-CACC changeover rules.
- PR-SCTP support includes `sctp_prsctp_prune_sent()`, `sctp_prsctp_prune_unsent()`, and `sctp_generate_fwdtsn()`, which move abandoned chunks aside and generate FWD-TSN chunks carrying stream skip state.
- Dependencies: stream scheduler hooks, transport timers/cwnd logic, output packet assembly, TSN arithmetic, per-association stats, and tracepoints.
- Risks: this file is state-dense and timer-heavy; correctness depends on keeping `outstanding_bytes`, `flight_size`, retransmit lists, and scheduler queues synchronized under all ack/retransmit/abandon paths.
- Study notes: this is the main congestion-control and reliability core visible in the subset. The SACK path is especially important for understanding retransmission and rwnd evolution.
