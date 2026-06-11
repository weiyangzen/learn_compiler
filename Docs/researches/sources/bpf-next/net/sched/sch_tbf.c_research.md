# Research: sources/bpf-next/net/sched/sch_tbf.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sched/sch_tbf.c`
Purpose: implements `tbf`, a token bucket filter qdisc for rate limiting, optionally with a peak-rate bucket and an inner child qdisc.

Important symbols/configuration:
- `struct tbf_sched_data` stores token state (`tokens`, `ptokens`, `t_c`), rate configs (`rate`, `peak`), burst/mtu timing limits, inner qdisc, and watchdog.
- `psched_ns_t2l()` and `psched_l2t_ns()` convert between byte lengths and time under configured rates.
- `tbf_change()` parses `TCA_TBF_*` netlink attrs, builds `psched_ratecfg`, derives `buffer`, `mtu`, `max_size`, updates/creates default fifo child, resets token state, and notifies offload.
- `tbf_dequeue()` peeks child head, refills tokens based on elapsed time, transmits if both steady-state and peak tokens allow, else arms watchdog for the deficit.
- `tbf_segment()` handles oversized GSO packets by segmenting before enqueue to child.

Dependencies:
- qdisc core, generic scheduler, watchdog timers, netlink, GSO helpers, qdisc offload helpers.

Integration role:
- Registers `"tbf"` as a classful qdisc with one child class; default child is a `bfifo`.
- Supports device offload through `TC_SETUP_QDISC_TBF`.

Risks:
- TBF is strictly head-of-line; shorter later packets are intentionally not considered when head packet cannot yet transmit.
- `limit` only controls the default fifo child; replacing the inner qdisc weakens that limit semantics.
- Rate precision depends on timer resolution and byte/time conversions.

Study notes:
- Separate “rate shaping” state from “queueing” state: the child qdisc holds packets, TBF only gates dequeue.
- Peak-rate logic is optional; `tbf_peak_present()` is the fast check.
