# Research: sources/bpf-next/drivers/md/dm-ps-historical-service-time.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-ps-historical-service-time.c`
- Purpose: device-mapper multipath path selector that estimates future latency using an exponentially weighted moving average of historical service time plus outstanding I/O count, with stale-path probing logic.
- Important symbols: `fixed_power()` and `fixed_ema()` implement fixed-point EMA math; `selector.weights[]` precomputes decay values by time bucket; `hst_compare()` is the core choice heuristic, combining service estimate, outstanding count, threshold multiplier, and stale-path rules; `hst_start_io()`/`hst_end_io()` maintain per-path outstanding count and historical latency.
- Dependencies: DM path-selector API, `ktime_get_ns()`, list/spinlock primitives, and kernel fixed-point arithmetic conventions.
- Integration role: plugs into DM multipath as an adaptive selector intended to avoid permanently starving stale-but-recoverable paths while still favoring low estimated service time.
- Risks: comparison math can still be subtle around overflow and stale logic; the code mitigates large `outstanding` counts by shifting but only after a threshold. `repeat_count` is parsed and stored but not used in the selection/start/end logic shown here. Time-bucket truncation trades precision for cost.
- Study notes: the stale-path branch is the differentiator versus simpler selectors: unloaded stale paths can receive probe traffic even if their historical estimate is poor.
