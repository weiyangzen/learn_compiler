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
