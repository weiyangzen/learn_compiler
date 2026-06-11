# Research: sources/bpf-next/block/bfq-iosched.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/block/bfq-iosched.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/block/bfq-iosched.c/chunk-bef22448f558-00001-of-00002_research.md` |
| 2 | 262144-270457 | `Docs/researches/chunks/sources/bpf-next/block/bfq-iosched.c/chunk-bef22448f558-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bef22448f558-00001-of-00002`

## `sources/bpf-next/block/bfq-iosched.c`

Partial view of BFQ’s main blk-mq elevator implementation. This chunk covers the scheduler’s core queue/request lifecycle, fairness heuristics, idling/injection logic, queue merge/split behavior, hardware-queue detection, and queue initialization/teardown.

- **Purpose:** Implements Budget Fair Queueing for block I/O. Service is budgeted in sectors rather than timeslices, with extra heuristics for low latency, soft real-time behavior, queue cooperation/merging, cgroup hierarchy support, and throughput preservation on different storage types.

- **Key data flow:** Requests are attached to `bfq_queue` objects (`RQ_BFQQ`, `RQ_BIC`), inserted into per-queue RB trees/FIFO lists, selected via `bfq_select_queue()`, dispatched by `bfq_dispatch_rq_from_bfqq()` / `__bfq_dispatch_request()`, and retired through `bfq_completed_request()` / `bfq_finish_requeue_request()`. Queue state is carried in `struct bfq_queue`, per-IO-context state in `struct bfq_io_cq`, and global device state in `struct bfq_data`.

- **Important flags/helpers:** `BFQ_BFQQ_FNS(...)` generates bitflag accessors for queue state such as `busy`, `wait_request`, `fifo_expire`, `has_short_ttime`, `IO_bound`, `in_large_burst`, `coop`, and `split_coop`. These flags drive almost every heuristic branch and are central to understanding BFQ behavior.

- **Scheduling and request ordering:** `bfq_choose_req()` picks between candidate requests using sync/meta preference plus seek-distance heuristics. `bfq_find_next_rq()`, `bfq_check_fifo()`, and the request-position RB tree (`bfq_rq_pos_tree_lookup()`, `bfq_pos_tree_add_move()`) combine deadline-style aging with locality-aware selection.

- **Budgeting and fairness:** `bfq_serv_to_charge()` charges sync, weight-raised, or asymmetric workloads at raw sectors, but inflates async charge with `bfq_async_charge_factor`. Budget updates happen in `bfq_updated_next_req()`, `bfq_bfqq_update_budg_for_activation()`, and `__bfq_bfqq_recalc_budget()`. `bfq_weights_tree_add/remove()` maintains active-weight accounting used by `bfq_asymmetric_scenario()` to decide when strict idling is needed for fairness.

- **Latency heuristics / weight raising:** Interactive and soft-RT promotion is handled by `bfq_update_bfqq_wr_on_rq_arrival()`, `bfq_wr_duration()`, `bfq_bfqq_end_wr()`, `bfq_update_wr_data()`, and `bfq_bfqq_softrt_next_start()`. The code dynamically raises queue weight, caps duration based on estimated device peak rate, and ends promotion early after enough service (`max_service_from_wr`) or burst/seeky evidence.

- **Idling and injection:** `bfq_better_to_idle()`, `idling_boosts_thr_without_issues()`, and `idling_needed_for_service_guarantees()` decide whether BFQ should plug dispatch for the in-service sync queue. `bfq_choose_bfqq_for_injection()` and `bfq_update_inject_limit()` implement controlled request injection from other queues to fill service holes without overly damaging latency.

- **Queue cooperation / merging:** `bfq_setup_cooperator()`, `bfq_setup_merge()`, `bfq_merge_bfqqs()`, `bfq_split_bfqq()`, and stable-merge helpers try to merge nearby/cooperating sync queues, especially for closely created queues in the same group/ioprio. State save/restore around merge/split is explicit (`bfq_bfqq_save_state()`, `bfq_bfqq_resume_state()`), which is important because merging suppresses independent latency heuristics and ownership.

- **Burst and waker detection:** `bfq_handle_burst()` tracks short queue-creation bursts to suppress misleading interactivity boosts for many-worker workloads. `bfq_check_waker()` detects producer/consumer synchronization patterns so BFQ can preferentially inject a “waker” queue and unblock the waiting queue sooner.

- **Depth limiting / tag pressure:** `bfq_limit_depth()` and `bfqq_request_over_limit()` restrict allocation depth for async IO, sync writes, and over-consuming queues/cgroups so one queue/group cannot monopolize tags and defeat BFQ’s service differentiation. This area is especially relevant for blk-mq + cgroup interactions.

- **Peak-rate autotuning:** `bfq_update_peak_rate()` and `bfq_update_rate_reset()` estimate device peak throughput from dispatch/completion timing and sequentiality samples, then `update_thr_responsiveness_params()` adjusts max budget and weight-raising duration inputs. The estimator is deliberately approximate and heavily filtered.

- **Multi-actuator support:** `bfq_actuator_index()`, `bfq_find_active_bfqq_for_actuator()`, and `bfq_find_bfqq_for_underused_actuator()` partition IO by independent access range and can inject work toward underused actuators. Initialization in `bfq_init_queue()` copies `ia_ranges` if present; otherwise BFQ falls back to a single-actuator model.

- **Kernel/config dependencies:** Relies on Linux block-mq/elevator internals (`blk-mq`, request queue flags, merge hooks, hrtimers, RB trees), optional cgroup scheduling (`CONFIG_BFQ_GROUP_IOSCHED`), and optional debug stats (`CONFIG_BFQ_CGROUP_DEBUG`). The file is tightly coupled to BFQ-specific headers like `bfq-iosched.h` and to blkcg/group helpers defined elsewhere.

- **Integration role:** This is the scheduler core attached to a `request_queue` via `bfq_init_queue()`. It registers lifecycle hooks for prepare/insert/merge/dispatch/finish/exit paths and toggles queue-wide behavior such as `QUEUE_FLAG_SQ_SCHED`, WBT defaults, async depth, and blk stat accounting.

- **Risks visible in this chunk:** Heuristic density is very high; correctness depends on subtle interactions among jiffies-based timers, request completion timing, merge/split reference accounting, and state flags. Likely bug-prone areas are stale references during queue merge chains, incorrect idling decisions under mixed workloads, fairness regressions from approximate asymmetry tests, and races around timer expiry vs. queue state changes.

- **Study notes:** Best reading order is `bfq_init_rq()` -> `bfq_insert_request()` / `__bfq_insert_request()` -> `bfq_add_request()` -> `bfq_select_queue()` -> `bfq_dispatch_rq_from_bfqq()` -> `bfq_completed_request()` / `bfq_bfqq_expire()`. Then separately trace the merge/split path and the idling/injection path; those are the two most complex behavior modifiers in this chunk.

### Chunk 2: `chunk-bef22448f558-00002-of-00002`

## `sources/bpf-next/block/bfq-iosched.c`

This chunk covers the BFQ scheduler’s userspace-facing tunables and module registration. The first helpers, `bfq_var_show()` and `bfq_var_store()`, provide generic integer sysfs formatting/parsing. Macro-generated `*_show` and `*_store` functions then expose `struct bfq_data` fields through elevator attributes, with explicit unit conversions between jiffies, milliseconds, microseconds, and nanoseconds.

Important symbols:
- `SHOW_FUNCTION` / `USEC_SHOW_FUNCTION`: build read handlers for fields such as `bfq_fifo_expire[]`, `bfq_back_max`, `bfq_slice_idle`, `bfq_timeout`, `strict_guarantees`, and `low_latency`.
- `STORE_FUNCTION` / `USEC_STORE_FUNCTION`: build write handlers with min/max clamping and unit conversion before updating `bfqd`.
- `bfq_max_budget_store()`: treats `0` as “auto-calculate” via `bfq_calc_max_budget()`, while also preserving the raw user choice in `bfq_user_max_budget`.
- `bfq_timeout_sync_store()`: keeps a compatibility name from CFQ, stores timeout in jiffies, and recomputes max budget if auto-budgeting is enabled.
- `bfq_strict_guarantees_store()`: boolean clamp plus side effect; enabling it forces `bfq_slice_idle` to at least `8 * NSEC_PER_MSEC`.
- `bfq_low_latency_store()`: boolean clamp plus side effect; disabling low latency calls `bfq_end_wr(bfqd)`.
- `bfq_attrs`: the sysfs attribute table, exported with mode `0644`.
- `iosched_bfq_mq`: the `elevator_type` registration object wiring BFQ callbacks into the block MQ elevator API.
- `bfq_init()` / `bfq_exit()`: module lifecycle, including optional `blkcg_policy_bfq` registration under `CONFIG_BFQ_GROUP_IOSCHED`, slab setup/teardown, `ref_wr_duration[]` initialization, and `elv_register()` / `elv_unregister()`.

Dependencies visible here are Linux block-layer elevator APIs (`struct elevator_queue`, `struct elv_fs_entry`, `struct elevator_type`), kernel parsing/time helpers (`kstrtoul`, `jiffies_to_msecs`, `msecs_to_jiffies`, `div_u64`, `NSEC_PER_*`), module infrastructure, and BFQ-local functions/data defined elsewhere in the file or subsystem (`bfq_calc_max_budget`, `bfq_end_wr`, request/merge/dispatch callbacks, slab helpers, `blkcg_policy_bfq`).

Integration role: this is the boundary between BFQ internals and kernel integration points. It exposes tuning knobs to sysfs, publishes the scheduler implementation to the elevator framework, and ensures optional cgroup policy plus internal caches are registered in the right order.

Risks and sharp edges:
- Several tunables have silent coercion/clamping; user writes may not persist exactly as entered.
- Units differ by attribute (`slice_idle` in ms, `slice_idle_us` in us, some fields stored in ns/jiffies internally), so misconfiguration is easy.
- `strict_guarantees` and `low_latency` writes have non-obvious side effects beyond flipping a flag.
- `max_budget=0` means auto mode, not zero budget.
- This snippet shows no explicit locking around sysfs stores; correctness likely depends on external serialization or BFQ’s broader locking model.

Study notes:
- `timeout_sync` keeps a legacy CFQ-compatible name even though the comment says it applies to both sync and async traffic.
- `slice_idle` and `slice_idle_us` are alternate views over the same underlying `bfq_slice_idle` field.
- `bfq_init()`’s `ref_wr_duration[]` comments encode performance heuristics directly in module init, which may matter when tracing scheduler behavior.
