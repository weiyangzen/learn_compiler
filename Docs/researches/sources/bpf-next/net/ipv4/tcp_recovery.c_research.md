# Research: sources/bpf-next/net/ipv4/tcp_recovery.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_recovery.c`
Purpose: loss-detection logic for RACK and NewReno, separate from packet transmission itself.

Important symbols/configuration:
- `tcp_rack_reo_wnd()` computes the reordering tolerance window from min RTT, srtt, and recovery sysctl flags.
- `tcp_rack_skb_timeout()` calculates whether a sent skb has aged past RACK’s loss threshold.
- `tcp_rack_detect_loss()` scans `tsorted_sent_queue`, marking expired skbs lost and optionally producing a reorder timeout.
- `tcp_rack_mark_lost()` schedules `ICSK_TIME_REO_TIMEOUT` if waiting longer may resolve reordering.
- `tcp_rack_reo_timeout()` enters recovery if needed and triggers retransmission.
- `tcp_newreno_mark_lost()` handles classic non-SACK loss marking.

Dependencies and integration role:
- Consumes send timestamps from `tcp_output.c` (`tsorted_sent_queue`, `tcp_skb_timestamp_us()`).
- Depends on TCP CA state, SACK bookkeeping, and timer APIs (`inet_csk_reset_xmit_timer`, `tcp_rearm_rto`).
- Integrates with retransmission engine via `tcp_xmit_retransmit_queue()`.

Risks:
- Queue scanning relies on strict ordering and correct maintenance of `tsorted_sent_queue`.
- RACK aggressiveness changes with reordering observations and sysctl flags; mis-tuning can cause spurious loss or slow recovery.
- `tcp_newreno_mark_lost()` may fragment retransmit skbs, so recovery correctness also depends on skb surgery in `tcp_output.c`.

Study notes:
- Read alongside `tcp_output.c` functions that move skbs into `tsorted_sent_queue`.
- Key state fields to follow are `tp->rack.*`, `sacked_out`, `reordering`, and CA state transitions.
