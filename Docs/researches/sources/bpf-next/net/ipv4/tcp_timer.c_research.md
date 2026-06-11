# Research: sources/bpf-next/net/ipv4/tcp_timer.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_timer.c`
Purpose: transmit-side timer framework for TCP: retransmit, delayed ACK, zero-window probe, keepalive, compressed-ACK hrtimer, and user-timeout clamping.

Important symbols/configuration:
- User-timeout clamping: `tcp_clamp_rto_to_user_timeout()`, `tcp_clamp_probe0_to_user_timeout()`.
- Timeout policy helpers: `tcp_write_timeout()`, `retransmits_timed_out()`, `tcp_out_of_resources()`, `tcp_orphan_retries()`, `tcp_mtu_probing()`.
- Delayed ACK path: `tcp_delack_timer_handler()`, `tcp_delack_timer()`, `tcp_send_delayed_ack()`.
- Retransmit path: `tcp_retransmit_timer()`, `tcp_write_timer_handler()`, `tcp_write_timer()`.
- Probe/keepalive paths: `tcp_probe_timer()`, `tcp_send_probe0()`, `tcp_keepalive_timer()`, `tcp_set_keepalive()`.
- Other timers: `tcp_fastopen_synack_timer()`, `tcp_compressed_ack_kick()`, `tcp_init_xmit_timers()`.

Dependencies and integration role:
- Drives transmit/recovery actions implemented in `tcp_output.c` and `tcp_recovery.c`.
- Uses `icsk_pending` event multiplexer with timer ids like `ICSK_TIME_RETRANS`, `ICSK_TIME_PROBE0`, `ICSK_TIME_LOSS_PROBE`, `ICSK_TIME_REO_TIMEOUT`.
- Consults many netns sysctls: retries, orphan policy, MTU probing, thin-stream linear timeouts, keepalive, user timeout.

Risks:
- Timer behavior mixes jiffies, usec timestamps, and user-configured millisecond timeouts; unit conversions are easy bug sources.
- Socket ownership deferral via `TCP_*_DEFERRED` flags must stay aligned with `tcp_release_cb()` in `tcp_output.c`.
- Orphan/resource-kill logic intentionally violates ideal TCP liveness for DoS resistance; policy regressions are user-visible.

Study notes:
- Start from `tcp_write_timer_handler()` to understand event dispatch.
- Cross-reference retransmit actions with `tcp_retransmit_skb()` / `tcp_send_loss_probe()` / `tcp_rack_reo_timeout()`.
