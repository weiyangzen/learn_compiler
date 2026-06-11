# Research: sources/bpf-next/net/sunrpc/timer.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/timer.c`
Purpose: RTT/RTO estimator for unreliable datagram RPC transports, implementing a Jacobson/Karels-style smoothed RTT and variance model.

Important symbols/configuration:
- Constants: `RPC_RTO_MAX`, `RPC_RTO_INIT`, `RPC_RTO_MIN`.
- `rpc_init_rtt`: initializes per-timer-class `srtt`, `sdrtt`, `ntimeouts`, and base `timeo`.
- `rpc_update_rtt`: updates smoothed RTT and deviation for timer classes `1..4`.
- `rpc_calc_rto`: returns `srtt/8 + sdrtt` capped at `RPC_RTO_MAX`, or base `timeo` for timer `0`.

Dependencies/integration role:
- Consumed by client transport timeout logic in `xprt.c`.
- Only relevant for datagram-style retry behavior; comment explicitly says not for stream transports.

Risks:
- Timer index `0` is treated specially and bypasses estimator updates.
- RTT updates ignore negative samples and coerce zero to one jiffy; low-resolution timing can distort very short RPCs.

Study notes:
- Small file, but central to retransmit timing semantics.
- Cross-read with `xprt_wait_for_reply_request_rtt` and `xprt_adjust_timeout`.
