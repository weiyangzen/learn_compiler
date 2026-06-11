# Research: sources/bcc/tools/tcpcong.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpcong.py`
- Purpose: measures time spent in TCP congestion-control states per flow, either as per-flow totals or histograms.
- Important symbols: `ipv4_stat`/`ipv6_stat` maps with `data_val_t{...last_ts,last_cong_stat}`; optional `dist` histogram keyed by congestion state and slot; three backend strategies: `tcp:tcp_cong_state_set` tracepoint, kfunc probes, or kprobes with sock caching.
- Dependencies/config: port-range filters are compiled in; runtime selects tracepoint support and kfunc support; uses manual bitfield decoding near `icsk_retransmits` when no tracepoint is available.
- Integration role: newer, compatibility-heavy TCP state-duration tool that tries multiple kernel instrumentation paths.
- Risks/study notes: the manual congestion-state extraction is fragile; durations are only added on state transitions, so time in the current state at snapshot time is not flushed; per-interval `clear()` discards ongoing accumulated state history after print.
