# Research: sources/bpf-next/net/sched/sch_etf.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_etf.c`
- Purpose: Earliest TxTime First scheduler for time-based transmission, optionally using deadline mode or hardware offload.
- Important symbols/config: `etf_sched_data` stores an rb-tree of queued skbs sorted by `skb->tstamp`, per-queue offload/deadline/clock config, `delta`, last transmitted txtime, and watchdog. `validate_input_params()` currently accepts only non-dynamic `CLOCK_TAI` and non-negative `delta`; `etf_enqueue_timesortedlist()` validates socket/txtime state and inserts into `rb_root_cached`; `etf_dequeue_timesortedlist()` either releases packets in `[txtime - delta, txtime]`, rewrites txtime in deadline mode, or drops expired packets with socket error reporting.
- Dependencies: qdisc watchdog, rb-tree helpers, socket/txtime APIs (`SOCK_TXTIME`, `sk_clockid`, errqueue reporting), and hardware offload via `ndo_setup_tc(TC_SETUP_QDISC_ETF)`.
- Integration role: standalone time-ordered qdisc used on a single TX queue, with optional driver-assisted scheduling. The queue discipline enforces application/socket contract as much as queue ordering.
- Risks: strict validation means user-visible failures depend on socket metadata and clock matching; expired packets can trigger asynchronous socket error queue traffic; offload only toggles driver state and does not replace the rb-tree scheduling path in this file; comments mention multiple clockids but validation currently hard-requires `CLOCK_TAI`, so behavior is intentionally narrower than the switch statement suggests.
- Study notes: concentrate on the two contract boundaries: socket-facing validation/error reporting (`is_packet_valid`, `report_sock_error`) and queue timing (`reset_watchdog`, `etf_dequeue_timesortedlist`).
