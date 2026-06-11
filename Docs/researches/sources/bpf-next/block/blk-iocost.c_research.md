# Research: sources/bpf-next/block/blk-iocost.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-iocost.c`
- Purpose: cgroup I/O controller implementing proportional control using a modeled virtual-time cost metric, adaptive rate control, debt/delay handling, and work conservation.
- Important symbols/config: core structs `ioc`, `ioc_gq`, `ioc_params`; builtin auto profiles `autop[]`; rq-qos hooks (`ioc_rqos_throttle`, `merge`, `done_bio`, `done`); timer-driven control loop `ioc_timer_fn()`; vtime helpers (`abs_cost_to_cost()`, `current_hweight()`); cgroup files `weight`, `cost.qos`, `cost.model`.
- Dependencies: rq-qos framework, blkcg policy framework, blk-stat/wbt, hrtimers/timers, per-cpu stats, cgroup config parsing, queue freeze/quiesce for live reconfiguration, tracepoints in `trace/events/iocost.h`.
- Integration role: sits in the request QoS path for MQ queues, charging BIOs by modeled cost, throttling or indebting issuers, periodically rebalancing weights/vrate, and exporting cgroup/device controls.
- Risks: this is mathematically dense and concurrency-heavy. Correctness depends on synchronized vtime snapshots, weight propagation across hierarchy, debt ownership of `inuse`, delay decay, and timer-period adaptation. Misreading units is a common hazard: wall time, vtime, absolute cost, and hweight-scaled cost are all different quantities.
- Study notes: study in layers: `calc_vtime_cost*()` for the model, `ioc_rqos_throttle()` for admission, `ioc_timer_fn()` for periodic feedback, then donation/debt helpers (`transfer_surpluses()`, `iocg_incur_debt()`, `ioc_forgive_debts()`). The top-of-file comment is essential context for the implementation.
