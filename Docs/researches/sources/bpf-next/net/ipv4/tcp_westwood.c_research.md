# Research: sources/bpf-next/net/ipv4/tcp_westwood.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_westwood.c`
Purpose: loadable TCP Westwood+ congestion control using end-to-end bandwidth estimation to reset `cwnd`/`ssthresh` after congestion.

Important symbols/configuration:
- Private state `struct westwood`: filtered bandwidth estimates, RTT window timing, byte accounting, RTT min/sample state.
- Initialization and sampling: `tcp_westwood_init()`, `tcp_westwood_pkts_acked()`, `westwood_update_window()`, `update_rtt_min()`.
- Bandwidth estimation: `westwood_do_filter()`, `westwood_filter()`, `westwood_fast_bw()`, `westwood_acked_count()`.
- Recovery behavior: `tcp_westwood_bw_rttmin()`, `tcp_westwood_event()` sets `ssthresh`/`cwnd` on `CA_EVENT_COMPLETE_CWR` and `CA_EVENT_LOSS`.
- Netlink info export via Vegas-compatible info struct in `tcp_westwood_info()`.

Dependencies and integration role:
- Uses ACK event hooks (`.in_ack_event`) in addition to `pkts_acked`.
- Reuses Reno for congestion avoidance and ssthresh baseline behavior outside Westwood’s specific estimation logic.
- Registers as `"westwood"`.

Risks:
- Estimator quality depends on ACK timing and accurate byte accounting across dupacks/partial ACKs.
- Uses jiffies-based RTT tracking, so low-RTT/high-rate paths may see coarser estimation.
- `rtt_min` reset behavior on loss is explicit and can materially change post-loss window targets.

Study notes:
- The distinction between `bw_ns_est` and `bw_est` is the two-stage low-pass filter.
- Read `westwood_acked_count()` carefully; it is the delayed-ACK compensation logic.
