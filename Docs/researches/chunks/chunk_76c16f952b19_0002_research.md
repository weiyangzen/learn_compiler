# Chunk Research: chunk_76c16f952b19_0002

Source path: `sources/linux/block/bfq-iosched.c`
Line range: 7381-7682

## Scope

This chunk is the tail of the BFQ blk-mq elevator implementation. It covers:

- sysfs show/store helpers for BFQ scheduler tunables;
- the `bfq_attrs[]` elevator attribute table;
- the `iosched_bfq_mq` `struct elevator_type` registration object;
- module initialization, teardown, and metadata.

It depends heavily on earlier chunks for the actual request scheduling, queue lifecycle, cgroup integration, and BFQ state definitions.

## APIs and Entry Points

- `bfq_var_show(unsigned int var, char *page)` formats a scheduler tunable as a decimal string with a trailing newline for sysfs reads.
- `bfq_var_store(unsigned long *var, const char *page)` parses a decimal sysfs write through `kstrtoul()`.
- `SHOW_FUNCTION(...)` generates sysfs read callbacks of shape `ssize_t (*)(struct elevator_queue *, char *)`.
  - Generated callbacks read `e->elevator_data` as `struct bfq_data *`.
  - Conversion selector `1` converts jiffies to milliseconds.
  - Conversion selector `2` converts nanoseconds to milliseconds.
  - Conversion selector `0` returns the raw stored value.
- `USEC_SHOW_FUNCTION(...)` generates a microsecond read callback for `slice_idle_us`.
- `STORE_FUNCTION(...)` generates sysfs write callbacks of shape `ssize_t (*)(struct elevator_queue *, const char *, size_t)`.
  - It parses an unsigned long, clamps it to `[MIN, MAX]`, then stores either raw, milliseconds-to-jiffies, or milliseconds-to-nanoseconds values.
- `USEC_STORE_FUNCTION(...)` generates the microsecond write callback for `slice_idle_us`.
- Handwritten store callbacks handle settings with side effects:
  - `bfq_max_budget_store()` updates both `bfq_max_budget` and `bfq_user_max_budget`; a user value of `0` re-enables automatic budget calculation through `bfq_calc_max_budget()`.
  - `bfq_timeout_sync_store()` updates `bfq_timeout` from milliseconds and recalculates `bfq_max_budget` when the budget is in auto mode.
  - `bfq_strict_guarantees_store()` clamps to boolean and, when strict guarantees are enabled, raises `bfq_slice_idle` to at least 8 ms.
  - `bfq_low_latency_store()` clamps to boolean and calls `bfq_end_wr()` before disabling low-latency mode.
- `bfq_attrs[]` exposes the sysfs attributes:
  - `fifo_expire_sync`
  - `fifo_expire_async`
  - `back_seek_max`
  - `back_seek_penalty`
  - `slice_idle`
  - `slice_idle_us`
  - `max_budget`
  - `timeout_sync`
  - `strict_guarantees`
  - `low_latency`
- `iosched_bfq_mq` is the scheduler descriptor registered with the block elevator core.
- `bfq_init()` is the module init entry point.
- `bfq_exit()` is the module exit entry point.
- `module_init(bfq_init)` and `module_exit(bfq_exit)` wire the init/exit functions into the kernel module lifecycle.

## Control Flow

Sysfs read flow:

1. The elevator sysfs layer resolves an `elv_fs_entry`.
2. The generated BFQ show callback obtains `struct bfq_data *bfqd` from `e->elevator_data`.
3. The callback reads a selected field from `bfqd`.
4. It converts units where needed.
5. `bfq_var_show()` writes the decimal value into the supplied page buffer.

Sysfs write flow for macro-generated attributes:

1. The generated store callback parses the user buffer with `bfq_var_store()`.
2. Parse errors from `kstrtoul()` are returned directly.
3. The parsed value is clamped to the macro-specified bounds.
4. The callback stores the converted value into the target `bfq_data` field.
5. On success, the sysfs byte count is returned.

Special write flows:

- `max_budget`:
  1. Parse decimal input.
  2. If input is `0`, calculate a runtime budget with `bfq_calc_max_budget()`.
  3. Otherwise clamp to `INT_MAX` and store as the explicit budget.
  4. Preserve the original post-clamp user mode in `bfq_user_max_budget`.
- `timeout_sync`:
  1. Parse decimal milliseconds.
  2. Clamp to `[1, INT_MAX]`.
  3. Store `msecs_to_jiffies(value)` in `bfq_timeout`.
  4. Recompute `bfq_max_budget` only if `bfq_user_max_budget == 0`.
- `strict_guarantees`:
  1. Parse and clamp to boolean.
  2. If transitioning from disabled to enabled, force `bfq_slice_idle >= 8 ms`.
  3. Store the boolean in `strict_guarantees`.
- `low_latency`:
  1. Parse and clamp to boolean.
  2. If transitioning from enabled to disabled, call `bfq_end_wr()` to end outstanding weight raising.
  3. Store the boolean in `low_latency`.

Scheduler registration flow:

1. `bfq_init()` optionally registers `blkcg_policy_bfq` when `CONFIG_BFQ_GROUP_IOSCHED` is enabled.
2. It initializes the BFQ queue slab cache through `bfq_slab_setup()`.
3. It initializes `ref_wr_duration[0]` and `[1]`, which are later used by weight-raising duration calculations and peak-rate estimation.
4. It registers `iosched_bfq_mq` with `elv_register()`.
5. On failure after slab setup, it destroys the slab cache and unregisters the blkcg policy when applicable.

Module exit flow:

1. `bfq_exit()` unregisters the elevator type with `elv_unregister()`.
2. It unregisters the blkcg policy when group scheduling is enabled.
3. It destroys the BFQ slab cache with `bfq_slab_kill()`.

## State and Data

This chunk reads or mutates these `struct bfq_data` fields:

- `bfq_fifo_expire[0]` and `[1]`: async/sync FIFO expiration thresholds, stored in nanoseconds but exposed in milliseconds.
- `bfq_back_max`: maximum backward seek distance.
- `bfq_back_penalty`: multiplier used to penalize backward seeks relative to forward seeks.
- `bfq_slice_idle`: idle-slice duration, stored in nanoseconds and exposed both as milliseconds and microseconds.
- `bfq_user_max_budget`: user-visible budget control; `0` means automatic budget.
- `bfq_max_budget`: active internal budget cap used by earlier scheduling paths.
- `bfq_timeout`: queue budget timeout, stored in jiffies and exposed in milliseconds.
- `strict_guarantees`: boolean controlling whether BFQ favors service guarantees over throughput.
- `low_latency`: boolean controlling low-latency weight-raising heuristics.

Global/module state touched here:

- `bfq_pool`: slab cache for `struct bfq_queue`, allocated by `bfq_slab_setup()` and destroyed by `bfq_slab_kill()`.
- `ref_wr_duration[2]`: initialized at module load for rotational/non-rotational reference weight-raising durations.
- `iosched_bfq_mq`: static elevator descriptor with function pointers and sysfs attributes.

## Dependencies

Kernel/block framework dependencies visible in this chunk:

- `struct elevator_queue`, `struct elevator_type`, `struct elevator_mq_ops`, and `struct elv_fs_entry`.
- `elv_register()` and `elv_unregister()` from the elevator core.
- `__ATTR()` and sysfs callback conventions.
- `module_init()`, `module_exit()`, `MODULE_ALIAS()`, `MODULE_AUTHOR()`, `MODULE_LICENSE()`, and `MODULE_DESCRIPTION()`.
- Unit/time helpers: `jiffies_to_msecs()`, `msecs_to_jiffies()`, `div_u64()`, `NSEC_PER_MSEC`, `NSEC_PER_USEC`.
- Parsing and constants: `kstrtoul()`, `INT_MAX`, `UINT_MAX`, `ENOMEM`.
- Slab APIs: `KMEM_CACHE()` and `kmem_cache_destroy()`.
- Optional cgroup policy hooks under `CONFIG_BFQ_GROUP_IOSCHED`: `blkcg_policy_register()`, `blkcg_policy_unregister()`, and `blkcg_policy_bfq`.

Internal BFQ dependencies defined outside this chunk:

- `struct bfq_data` and `struct bfq_io_cq` declarations in `bfq-iosched.h`.
- `bfq_calc_max_budget()`.
- `bfq_end_wr()`.
- `bfq_slab_setup()` and `bfq_slab_kill()` are adjacent to the chunk boundary, with `bfq_slab_kill()` just before the requested range and `bfq_slab_setup()` partly before it.
- All operation callbacks installed into `iosched_bfq_mq.ops`:
  - `bfq_limit_depth`
  - `bfq_prepare_request`
  - `bfq_finish_requeue_request`
  - `bfq_finish_request`
  - `bfq_exit_icq`
  - `bfq_insert_requests`
  - `bfq_dispatch_request`
  - `bfq_allow_bio_merge`
  - `bfq_bio_merge`
  - `bfq_request_merge`
  - `bfq_requests_merged`
  - `bfq_request_merged`
  - `bfq_has_work`
  - `bfq_depth_updated`
  - `bfq_init_queue`
  - `bfq_exit_queue`
- Generic red-black request navigation callbacks `elv_rb_latter_request` and `elv_rb_former_request`.

## Risks and Edge Cases

- `bfq_var_show()` accepts `unsigned int`, but generated show callbacks pass a `u64 __data`. Large nanosecond-derived values are converted before printing for the current attributes, but raw future attributes using this helper could truncate above 32 bits.
- Macro-generated store callbacks multiply user input by `NSEC_PER_MSEC` or `NSEC_PER_USEC` after clamping. The millisecond variants clamp to `INT_MAX`, which keeps the product within `u64`, and the microsecond variant clamps to `UINT_MAX`, also safe for `u64`.
- The generated stores do not trigger secondary recomputation. For example, changing `slice_idle` can affect idling behavior immediately, while only `timeout_sync_store()` explicitly recomputes auto `bfq_max_budget`.
- `bfq_strict_guarantees_store()` has a hidden side effect: enabling strict guarantees can mutate `bfq_slice_idle`. Users writing `strict_guarantees=1` may observe `slice_idle` change even without directly writing that attribute.
- `bfq_low_latency_store()` calls `bfq_end_wr()` before flipping `low_latency` to false. Correctness depends on `bfq_end_wr()` fully clearing weight-raising state while the elevator sysfs path serializes the attribute callback.
- The elevator sysfs layer serializes show/store callbacks with `e->sysfs_lock`, but BFQ dispatch, completion, and merge paths read these tunables through `bfq_data` outside this chunk. This suggests normal concurrent tunable visibility rather than transactional updates.
- `bfq_init()` registers the blkcg policy before slab setup and elevator registration. Its error path correctly unregisters the policy if later setup fails, but the policy unregister label is shared by both slab failure and elevator registration failure.
- `bfq_exit()` unregisters the elevator before destroying the slab cache, matching the expected lifecycle that existing queues are torn down before allocator destruction.

## Unresolved Cross-Chunk References

- The exact semantics of `bfq_calc_max_budget()` are defined earlier around the peak-rate and timeout logic; this chunk only calls it.
- The full side effects of `bfq_end_wr()` are defined earlier and include low-latency weight-raising cleanup.
- The request scheduling behavior reached through `iosched_bfq_mq.ops` is outside this chunk and must be read from earlier regions of `bfq-iosched.c`.
- `bfq_init_queue()` initializes the `bfq_data` fields exposed here before sysfs users can tune them; that initialization is outside the requested range.
- `blkcg_policy_bfq` and group scheduling details live in `bfq-cgroup.c` and related earlier declarations.
- The elevator core's sysfs registration, locking, and callback invocation are implemented in `elevator.c`; this chunk only supplies the attribute table and callbacks.
