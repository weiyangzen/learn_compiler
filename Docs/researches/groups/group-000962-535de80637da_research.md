## `sources/bpf-next/block/blk-core.c`
- Purpose: core block-layer queue and bio submission plumbing: queue lifetime, queue entry/exit, request op/error translation, BIO submission validation, plugging, polling, and I/O accounting.
- Important symbols/config: `blk_op_name[]`/`blk_op_str()`, `blk_errors[]` with `errno_to_blk_status()` and `blk_status_to_errno()`, queue ref/lifetime helpers (`blk_alloc_queue()`, `blk_put_queue()`), queue gating (`blk_queue_enter()`, `__bio_queue_enter()`), submission path (`submit_bio()`, `submit_bio_noacct()`), plug helpers (`blk_start_plug()`, `blk_finish_plug()`), `kblockd_workqueue`, `CONFIG_FAIL_MAKE_REQUEST`.
- Dependencies: request queue internals from `blk.h`, blk-mq submission/release paths, blk cgroup/throttle/ioprio helpers, PM/runtime resume helpers, zoned device checks, blk-crypto support checks, tracepoints in `trace/events/block.h`.
- Integration role: this is the front door for most block I/O. It normalizes BIOs before dispatch, enforces device/queue constraints, decides whether to route to `blk_mq_submit_bio()` or disk `fops->submit_bio()`, and records accounting/stats used by other subsystems.
- Risks: many correctness edges are here: freeze/dying queue races around `q_usage_counter`, partition remap and end-of-device validation, flush feature filtering, zoned append restrictions, atomic write size validation, and recursive submission handling via `current->bio_list`.
- Study notes: trace `submit_bio()` -> `submit_bio_noacct()` -> `submit_bio_noacct_nocheck()` -> `__submit_bio*()`; separately study queue freeze/PM interaction (`blk_try_enter_queue`, waitqueue wakeups) and plug lifecycle.

## `sources/bpf-next/block/blk-crypto-fallback.c`
- Purpose: software fallback for inline encryption using the kernel crypto API when hardware inline encryption is unavailable.
- Important symbols/config: module params `num_prealloc_bounce_pg`, `num_keyslots`, `num_prealloc_fallback_crypt_ctxs`; `bio_fallback_crypt_ctx`; fallback keyslot state in `blk_crypto_fallback_keyslot`; write path `blk_crypto_fallback_encrypt_bio()`, read path `blk_crypto_fallback_decrypt_endio()`/`blk_crypto_fallback_decrypt_bio()`, init path `blk_crypto_fallback_init()` and per-mode setup `blk_crypto_fallback_start_using_mode()`.
- Dependencies: crypto API `crypto_sync_skcipher`, blk-crypto profile/keyslot API, bioset/mempool/page-pool allocation, workqueue-based deferred decryption, blkg association cloning for encrypted bounce BIOs.
- Integration role: `blk_crypto_fallback_bio_prep()` transforms encrypted BIOs into ordinary BIOs for the rest of the stack: WRITE submits encrypted bounce BIOs, READ rewrites `bi_end_io` to decrypt in a workqueue after completion.
- Risks: memory pressure and deadlock avoidance drive heavy preallocation; partial encryption failures unwind through synthetic completion paths; correctness depends on preserving the original `bvec_iter` across BIO splitting and on DUN increments matching per-data-unit processing.
- Study notes: follow the two separate lifecycles: WRITE clones/encrypts/submits new BIOs; READ keeps the BIO in place and defers in-place decryption from endio. The keyslot model intentionally mimics single-context hardware slots.

## `sources/bpf-next/block/blk-crypto-internal.h`
- Purpose: internal blk-crypto interface layer tying request/BIO helpers, profile/keyslot APIs, fallback hooks, and config-dependent stubs together.
- Important symbols/config: `struct blk_crypto_mode`, `blk_crypto_modes[]`, mergeability helpers (`bio_crypt_ctx_*`), request helpers (`blk_crypto_rq_*`), BIO helpers (`bio_crypt_advance()`, `bio_crypt_free_ctx()`), fallback entrypoints (`blk_crypto_fallback_bio_prep()`, `blk_crypto_fallback_start_using_mode()`), `CONFIG_BLK_INLINE_ENCRYPTION` and `CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK`.
- Dependencies: `bio`, `request`, `blk_crypto_profile`, and compile-time feature flags; many helpers collapse to permissive or failing stubs when inline encryption is disabled.
- Integration role: central private header for the block crypto implementation files and callers in request assembly/merge paths.
- Risks: behavior changes significantly by Kconfig; callers must understand when helpers are no-ops versus real resource management, especially around keyslot acquisition/release and merge checks.
- Study notes: use this file as the map of the subsystem: it shows which operations are core, which are optional fallback, and which are request-path hooks.

## `sources/bpf-next/block/blk-crypto-profile.c`
- Purpose: device-independent inline-encryption profile and keyslot management, including allocation, reuse, eviction, capability handling, and wrapped-key helper dispatch.
- Important symbols/config: `struct blk_crypto_keyslot`; profile init/destroy (`blk_crypto_profile_init()`, `blk_crypto_profile_destroy()`), keyslot lifecycle (`blk_crypto_get_keyslot()`, `blk_crypto_put_keyslot()`, `__blk_crypto_evict_key()`), PM-aware hardware entry wrappers (`blk_crypto_hw_enter/exit`), capability helpers (`__blk_crypto_cfg_supported()`, `blk_crypto_intersect_capabilities()`, `blk_crypto_has_capabilities()`, `blk_crypto_update_capabilities()`).
- Dependencies: `blk_crypto_profile` fields from public headers, runtime PM, lockdep dynamic keying, waitqueues/LRU idle-slot list, hash table keyed by `struct blk_crypto_key *`, and low-level ops supplied by drivers or fallback.
- Integration role: this is the reusable middle layer between upper block code and hardware/fallback-specific `ll_ops`; drivers register a profile on the queue and upper layers consume it uniformly.
- Risks: keyslot lookup hashes by key pointer identity, not key bytes; eviction assumes no outstanding refs and warns on violations; PM and lock ordering are delicate because device resume can recursively touch profile state.
- Study notes: the main control flow is "lookup existing slot under read lock; otherwise wait for idle slot under write lock, program it, publish in hash, then refcount it."

## `sources/bpf-next/block/blk-crypto-sysfs.c`
- Purpose: exposes queue crypto capabilities under `/sys/block/<disk>/queue/crypto/`.
- Important symbols/config: `struct blk_crypto_kobj`, `struct blk_crypto_attr`, fixed attrs (`hw_wrapped_keys`, `max_dun_bits`, `num_keyslots`, `raw_keys`), dynamic per-mode attrs populated in `blk_crypto_sysfs_init()`, register/unregister functions.
- Dependencies: `blk_crypto_profile` contents, kobject/sysfs infrastructure, `blk_crypto_modes[]` names for dynamic mode files.
- Integration role: read-only introspection layer for userspace to discover device encryption capabilities and supported modes/data-unit masks.
- Risks: visibility is capability-driven, so missing files are meaningful; mode attributes rely on `BLK_ENCRYPTION_MODE_INVALID == 0` and boot-time setup of the attribute array.
- Study notes: the per-mode subtree reports bitmasks, not prose; tie its values back to `profile->modes_supported[]` and `data_unit_size` support encoding.

## `sources/bpf-next/block/blk-crypto.c`
- Purpose: top-level blk-crypto implementation for BIO/request crypto context handling, key initialization, config support checks, fallback dispatch, and ioctl wrappers for wrapped-key operations.
- Important symbols/config: `blk_crypto_modes[]`, mempool-backed `bio_crypt_ctx` init, context APIs (`bio_crypt_set_ctx()`, `__bio_crypt_clone()`, `__bio_crypt_free_ctx()`), DUN math (`bio_crypt_dun_increment()`, `bio_crypt_dun_is_contiguous()`), request prep/keyslot helpers, submission decision point `__blk_crypto_submit_bio()`, key lifecycle (`blk_crypto_init_key()`, `blk_crypto_start_using_key()`, `blk_crypto_evict_key()`), ioctl handlers.
- Dependencies: blk-crypto profile/internal header, mempool/slab allocation, block-device native capability checks, optional fallback module, and userspace ABI structs/constants for key import/generate/prepare ioctls.
- Integration role: glue between filesystems/block users that tag BIOs with encryption context and the underlying native or fallback encryption mechanisms.
- Risks: key validation is strict on mode/key type/size/data-unit size; fallback only supports raw keys; ioctl paths handle sensitive buffers and must zero temporary key material on all exits.
- Study notes: the important branch is native support vs fallback in `__blk_crypto_submit_bio()` and `blk_crypto_start_using_key()`. Request mergeability depends on DUN continuity, not just key equality.

## `sources/bpf-next/block/blk-flush.c`
- Purpose: state machine for sequencing `REQ_PREFLUSH` and `REQ_FUA` around data writes when device cache semantics require preflush and/or postflush operations.
- Important symbols/config: sequence bits `REQ_FSEQ_*`, pending timeout `FLUSH_PENDING_TIMEOUT`, state helpers (`blk_flush_cur_seq()`, `blk_flush_complete_seq()`), flush request endio `flush_end_io()`, scheduler `blk_kick_flush()`, data completion `mq_flush_data_end_io()`, entrypoint `blk_insert_flush()`, userspace helper `blkdev_issue_flush()`.
- Dependencies: blk-mq queueing/requeueing/tag handling, queue write-cache and FUA capability flags, per-hctx `blk_flush_queue`, request completion path semantics.
- Integration role: intercepts flush/FUA-marked requests and either short-circuits, passes them through directly, or turns them into multi-step preflush/data/postflush execution while preserving original request completion behavior.
- Risks: sequencing is subtle: some requests complete twice internally, tags are borrowed/reused for synthetic flush requests, and pending/running indices plus `flush_data_in_flight` gates determine when flushes can issue.
- Study notes: start with the policy table in `blk_insert_flush()`: no-op, direct data, data+postflush, or full state machine. Then trace how `flush_end_io()` advances every waiting request to its next stage.

## `sources/bpf-next/block/blk-ia-ranges.c`
- Purpose: manages "independent access ranges" metadata for a disk and publishes it in sysfs.
- Important symbols/config: sysfs ktypes for range set and individual entries, registration/unregistration helpers, validation/sorting logic (`disk_check_ia_ranges()`), change detection, public alloc/set APIs.
- Dependencies: `gendisk`, `request_queue->sysfs_lock`, kobject lifetime rules, disk capacity via `get_capacity()`.
- Integration role: lets drivers attach a partitioning of disk LBAs into concurrent-positioning ranges and exposes each range’s `sector`/`nr_sectors` as sysfs objects.
- Risks: validity rules are strict: ranges must be non-empty, fully cover capacity, have no holes, and end up sorted by starting sector. Registration failure paths carefully unwind partially-added kobjects.
- Study notes: the code mutates range order in place while validating; callers should treat the provided `iars` as owned/normalized by this layer after `disk_set_independent_access_ranges()`.

## `sources/bpf-next/block/blk-integrity.c`
- Purpose: block-layer integrity metadata helpers for protection information (PI/DIF), merge checks, ioctl capability reporting, and integrity sysfs attributes.
- Important symbols/config: `blk_rq_count_integrity_sg()`, `blk_get_meta_cap()`, `blk_rq_integrity_map_user()`, merge checks (`blk_integrity_merge_rq()`, `blk_integrity_merge_bio()`), profile naming `blk_integrity_profile_name()`, sysfs attrs under `integrity/`.
- Dependencies: `blk_integrity` settings in queue limits, bio integrity payload helpers, user ABI for `FS_IOC_GETLBMD_CAP`, queue limits update/commit path, T10 PI tuple layouts.
- Integration role: connects queue integrity capabilities to request assembly, userspace querying, and admin-facing sysfs toggles for read verify / write generate behavior.
- Risks: integrity merge rules depend on flags, app tag, segment counts, and gap checks; sysfs toggles invert stored flags (`NOVERIFY`, `NOGENERATE`), so read/write semantics are easy to misread.
- Study notes: `blk_get_meta_cap()` is the clearest summary of exported integrity capability structure; use it to map kernel flags to user-visible metadata semantics.

## `sources/bpf-next/block/blk-ioc.c`
- Purpose: manages task `io_context` objects and, when enabled, per-queue/per-context `io_cq` associations for I/O schedulers.
- Important symbols/config: cache `iocontext_cachep`, ref/lifetime helpers (`put_io_context()`, `exit_io_context()`), task priority API `set_task_ioprio()`, fork inheritance `__copy_io()`, and under `CONFIG_BLK_ICQ` the icq lookup/create/destroy paths (`ioc_lookup_icq()`, `ioc_find_get_icq()`, `ioc_clear_queue()`).
- Dependencies: task locking, creds/security hook `security_task_setioprio()`, scheduler elevator hooks (`init_icq`, `exit_icq`), radix tree + RCU for fast lookup, queue lock ordering.
- Integration role: provides per-task I/O priority state and optional scheduler-private per-task/per-queue context objects used in I/O issue paths.
- Risks: icq teardown is concurrency-heavy and uses async work to avoid lock inversion with `queue_lock`; hint pointer and radix tree are RCU-protected, so lifetime assumptions are subtle.
- Study notes: separate the always-present `io_context` lifecycle from the optional `io_cq` attachment layer. The latter exists only for schedulers that need per-task queue state.

## `sources/bpf-next/block/blk-iocost.c`
- Purpose: cgroup I/O controller implementing proportional control using a modeled virtual-time cost metric, adaptive rate control, debt/delay handling, and work conservation.
- Important symbols/config: core structs `ioc`, `ioc_gq`, `ioc_params`; builtin auto profiles `autop[]`; rq-qos hooks (`ioc_rqos_throttle`, `merge`, `done_bio`, `done`); timer-driven control loop `ioc_timer_fn()`; vtime helpers (`abs_cost_to_cost()`, `current_hweight()`); cgroup files `weight`, `cost.qos`, `cost.model`.
- Dependencies: rq-qos framework, blkcg policy framework, blk-stat/wbt, hrtimers/timers, per-cpu stats, cgroup config parsing, queue freeze/quiesce for live reconfiguration, tracepoints in `trace/events/iocost.h`.
- Integration role: sits in the request QoS path for MQ queues, charging BIOs by modeled cost, throttling or indebting issuers, periodically rebalancing weights/vrate, and exporting cgroup/device controls.
- Risks: this is mathematically dense and concurrency-heavy. Correctness depends on synchronized vtime snapshots, weight propagation across hierarchy, debt ownership of `inuse`, delay decay, and timer-period adaptation. Misreading units is a common hazard: wall time, vtime, absolute cost, and hweight-scaled cost are all different quantities.
- Study notes: study in layers: `calc_vtime_cost*()` for the model, `ioc_rqos_throttle()` for admission, `ioc_timer_fn()` for periodic feedback, then donation/debt helpers (`transfer_surpluses()`, `iocg_incur_debt()`, `ioc_forgive_debts()`). The top-of-file comment is essential context for the implementation.
