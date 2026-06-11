# Research: sources/bpf-next/net/rxrpc/rtt.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/rtt.c`
- Purpose: RTT/RTO estimation adapted from TCP. `rxrpc_rtt_estimator()` updates `srtt_us`, `mdev_us`, and `rttvar_us`; `rxrpc_set_rto()` applies clamping; `rxrpc_call_add_rtt()` records samples and updates peer-visible `recent_srtt_us`/`recent_rto_us`; `rxrpc_get_rto_backoff()` applies exponential backoff.
- Integration/risk/study: used by ACK/request-ACK logic, retransmission timers, and peer statistics. The implementation intentionally diverges from textbook explanations with hardcoded minima and Jacobson-style scaling; also note the commented-out `minmax_reset()` in `rxrpc_call_init_rtt()`, which suggests partially disabled min-RTT bookkeeping.
