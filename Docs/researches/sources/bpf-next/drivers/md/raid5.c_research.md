# Research: sources/bpf-next/drivers/md/raid5.c

Source group: `group-002098-7dc611a9ff6b`
Grouped report: `Docs/researches/groups/group-002098-7dc611a9ff6b_research.md`

## `sources/bpf-next/drivers/md/raid5.c`

Purpose: core Linux MD personality for RAID4/5/6. It owns stripe-cache management, logical-to-physical mapping, read/write submission, parity/Q computation, recovery/resync/reshape, journal/PPL integration, sysfs controls, and module registration for `raid4`, `raid5`, and `raid6`.

Important symbols/configuration:
- `struct r5conf`: central array state, stripe cache, device table, worker groups, reshape state, bitmap/log state, and tuning knobs.
- `struct stripe_head`: per-stripe state machine with per-disk `struct r5dev`, refcounting, hash/list membership, batch metadata, parity/check/reconstruct state.
- `struct stripe_request_ctx`: per-bio request context tracking covered stripe sectors, batch chaining, and flush propagation.
- Mapping helpers: `raid5_compute_sector()`, `raid5_compute_blocknr()`, `stripe_set_idx()`, `raid6_d0()`, `raid6_idx_to_slot()`.
- Stripe lifecycle/cache: `raid5_get_active_stripe()`, `raid5_release_stripe()`, `handle_stripe()`, `analyse_stripe()`, `grow_stripes()`, `resize_stripes()`, `shrink_stripes()`.
- IO/parity engine: `ops_run_io()`, `raid_run_ops()`, `ops_run_compute5/6_*()`, `ops_run_reconstruct5/6()`, `ops_run_prexor5/6()`, `ops_run_check_p/pq()`.
- Reshape/recovery: `raid5_sync_request()`, `reshape_request()`, `raid5_start_reshape()`, `end_reshape()`, `raid5_finish_reshape()`.
- Runtime knobs: module param `devices_handle_discard_safely`; sysfs attrs `stripe_cache_size`, `rmw_level`, `stripe_size`, `preread_bypass_threshold`, `skip_copy`, `group_thread_cnt`.
- Personalities: `raid4_personality`, `raid5_personality`, `raid6_personality`.

Dependencies:
- Kernel block/md stack: `<linux/blkdev.h>`, `md.h`, `raid5.h`, `raid0.h`, `md-bitmap.h`, `raid5-log.h`.
- Async parity/copy offload: `<linux/async_tx.h>`, `<linux/raid/pq.h>`, `raid6_call.*`, `async_xor_*`, `async_gen_syndrome()`, `async_raid6_*_recov()`.
- Concurrency/runtime infra: workqueues, kthreads, per-cpu storage, CPU hotplug, shrinker, waitqueues, seqcount, spinlocks, llist/hlist/list helpers.
- Log/cache helpers are externalized: `r5c_*`, `r5l_*`, `log_*` functions drive journal/PPL behavior but are not defined here.

Integration role:
- This file is the operational heart of MD RAID parity arrays: `raid5_make_request()` turns bios into stripe work, `handle_stripe()` advances the stripe state machine, and `ops_run_io()` emits actual device bios.
- `raid5_run()` binds the personality to an `mddev`, validates layout/chunk/reshape state, allocates caches/percpu scratch buffers, installs sysfs attrs, sets queue limits, and initializes log/PPL support.
- `raid5d()` and `raid5_do_work()` are the background executors draining released stripes, delayed work, retry reads, bitmap flushes, and deferred bio dispatch.
- Module init/exit registers the three personalities and shared worker/hotplug infrastructure.

Risks:
- Concurrency is extremely dense: `device_lock`, per-hash locks, `stripe_lock`, waitqueues, seqcount generation tracking, refcounted release lists, and batch lists all interact.
- Stripe state is bit-driven and nonlocal; correctness depends on many flag combinations such as `STRIPE_HANDLE`, `STRIPE_ACTIVE`, `STRIPE_DELAYED`, `STRIPE_PREREAD_ACTIVE`, `R5_LOCKED`, `R5_UPTODATE`, `R5_InJournal`.
- Reshape paths are especially subtle: old/new geometry coexist, generation checks guard stale stripe reuse, and reads/writes can be retried or stalled around `reshape_progress`/`reshape_safe`.
- Journal/PPL/writeback cache behavior adds alternate write paths, extra-page handling, deferred flushing, and failure-mode branches that complicate normal RMW/RCW reasoning.
- Discard is intentionally gated by `devices_handle_discard_safely`; unsafe zero-after-discard semantics would risk parity/data inconsistency.
- Error handling mixes retry, badblock marking, replacement writes, and degraded-mode reconstruction; small ordering bugs here can corrupt recovery semantics.

Study notes:
- Best reading path is `setup_conf()` -> `raid5_run()` -> `raid5_make_request()` -> `make_stripe_request()` -> `raid5_get_active_stripe()` / `add_stripe_bio()` -> `handle_stripe()` -> `raid_run_ops()` / `ops_run_io()`.
- Treat `analyse_stripe()` as the summary phase: it derives the per-iteration facts that drive all later decisions in `handle_stripe()`.
- Separate the write strategies mentally: read-modify-write vs reconstruct-write, plus journal/PPL variants. `handle_stripe_dirtying()` and `schedule_reconstruction()` are the main decision points.
- For RAID6 understanding, focus on slot ordering and syndrome source setup: `raid6_d0()`, `raid6_idx_to_slot()`, `set_syndrome_sources()`, then the compute/check/reconstruct helpers.
- For reshape, track the distinction between logical sectors, stripe sectors, old/new layouts, and “ahead/inside/behind reshape” decisions via `get_reshape_loc()`.
- Sysfs/runtime tuning directly affects behavior here, especially cache sizing, threading, preread bypass, stripe size, and RMW policy.
