## `sources/bpf-next/drivers/md/dm-vdo/slab-depot.c`
- Purpose: core implementation of VDO slab management. It owns slab journals, reference-count blocks, slab summary writes, allocator queues, recovery/scrubbing, depot load/drain/resume, and resize registration.
- Key symbols/configuration: journal lifecycle (`initialize_journal_state`, `add_entries`, `commit_tail`, `reap_slab_journal`, `update_tail_block_location`); refcount mutation (`update_reference_count`, `adjust_reference_count`, `vdo_modify_reference_count`, `vdo_allocate_block`); recovery/scrub (`load_slab_journal`, `load_reference_blocks`, `apply_journal_entries`, `scrub_slabs`); depot/allocator lifecycle (`vdo_decode_slab_depot`, `vdo_load_slab_depot`, `vdo_prepare_slab_depot_to_allocate`, `vdo_drain_slab_depot`, `vdo_resume_slab_depot`, `vdo_prepare_to_grow_slab_depot`).
- Dependencies/integration: heavily tied to `admin-state`, `completion`, `wait-queue`, `vio`/`bio`, `priority-table`, `recovery-journal`, `action-manager`, and `dm_kcopyd`; thread confinement is explicit, with per-zone allocator threads and admin/journal-thread orchestration through the action manager.
- Risks/study notes: correctness depends on subtle ordering/flush rules (`REQ_PREFLUSH` before summary/refcount writes, flush before reap), lock-count accounting across `journal->locks`, and state-machine gates (`WAITING_FOR_RECOVERY`, scrubbing/rebuilding/draining). Watch the partial-write path, replay/rebuild distinctions, and persisted assumptions like fullness-hint encoding and the zero-byte scan optimization.

## `sources/bpf-next/drivers/md/dm-vdo/slab-depot.h`
- Purpose: public data model and API for the slab depot subsystem; declares slab, journal, scrubber, allocator, and depot structures plus lifecycle/allocation entry points.
- Key symbols/configuration: `struct slab_journal`, `reference_block`, `vdo_slab`, `slab_scrubber`, `block_allocator`, `slab_depot`; constants `BLOCK_ALLOCATOR_VIO_POOL_SIZE` and `BLOCK_ALLOCATOR_REFCOUNT_VIO_POOL_SIZE`; state enums `reference_status`, `slab_rebuild_status`, `block_allocator_drain_step`, `slab_depot_load_type`.
- Dependencies/integration: includes async/admin/recovery primitives (`admin-state.h`, `completion.h`, `recovery-journal.h`, `vio.h`, `wait-queue.h`) and stats/types headers; exposes all cross-module APIs used by the rest of dm-vdo.
- Risks/study notes: layout here matters because `.c` code assumes single-thread-per-zone ownership rather than fine-grained locks. Many fields are mutable state machines or lock surrogates (`slab_journal_lock`, `summary_state`, `dirty_slab_journals`), so understanding field invariants is prerequisite to reading the implementation.

## `sources/bpf-next/drivers/md/dm-vdo/statistics.h`
- Purpose: defines the statistics schema exported by VDO, including allocator, journal, slab summary, refcount, block map, bio, memory, and index counters.
- Key symbols/configuration: `STATISTICS_VERSION = 36`; small component structs (`commit_statistics`, `slab_journal_statistics`, `slab_summary_statistics`, `ref_counts_statistics`) and the top-level `struct vdo_statistics`.
- Dependencies/integration: depends only on `types.h`; `slab-depot.c` fills the allocator/refcount/slab-journal/slab-summary portions via `vdo_get_slab_depot_statistics`.
- Risks/study notes: this is effectively an ABI/reporting contract. Field order, sizes, and the version constant are compatibility-sensitive; adding/reordering fields would affect consumers that expect versioned layouts.

## `sources/bpf-next/drivers/md/dm-vdo/status-codes.c`
- Purpose: registers VDO-specific status codes with the shared error framework and maps internal codes back to kernel-facing errno values.
- Key symbols/configuration: `vdo_status_list[]`, `vdo_register_status_codes()`, `vdo_status_to_errno()`. The registration path uses `BUILD_BUG_ON` to keep enum count and string table aligned.
- Dependencies/integration: uses `errors.h` registration/stringification helpers and `logger.h` for fallback logging when unknown internal errors are coerced to `-EIO`.
- Risks/study notes: `vdo_status_to_errno()` treats `<= 0` as already-OS-consumable and `< 1024` as plain errno; all other unmapped VDO/UDS codes collapse to `-EIO`. That is simple but loses specificity outside a few hand-mapped cases.

## `sources/bpf-next/drivers/md/dm-vdo/status-codes.h`
- Purpose: declares the VDO error-code block and enumerates all VDO-specific status values.
- Key symbols/configuration: range math (`UDS_ERRORS_BLOCK_SIZE`, `VDO_ERRORS_BLOCK_START/END`) and `enum vdo_status_codes` from `VDO_NOT_IMPLEMENTED` through `VDO_INVALID_ADMIN_STATE`.
- Dependencies/integration: layered on top of `errors.h`; consumed broadly anywhere VDO code returns internal status values and by `status-codes.c` for registration/errno translation.
- Risks/study notes: enum values are effectively stable identifiers shared with the error subsystem, so reordering or inserting values in the middle would be compatibility-sensitive.

## `sources/bpf-next/drivers/md/dm-vdo/string-utils.c`
- Purpose: tiny formatting helper for incremental buffer appends.
- Key symbols/configuration: `vdo_append_to_buffer()` uses `vsnprintf`, advances the cursor on success, and clamps to `buf_end` on truncation.
- Dependencies/integration: implementation companion to `string-utils.h`; suitable for log/status-string assembly without repeated manual pointer math.
- Risks/study notes: caller must provide a valid `[buffer, buf_end)` range. On truncation the returned pointer becomes `buf_end`, so subsequent appends are effectively no-ops unless the caller checks space.

## `sources/bpf-next/drivers/md/dm-vdo/string-utils.h`
- Purpose: declares lightweight string helpers.
- Key symbols/configuration: inline `vdo_bool_to_string(bool)` and `vdo_append_to_buffer(... ) __printf(3,4)` for format checking.
- Dependencies/integration: includes kernel string/format headers; used in status/logging code such as allocator/journal dumps.
- Risks/study notes: minimal surface area; the main contract is format-string correctness and caller-managed buffer bounds.

## `sources/bpf-next/drivers/md/dm-vdo/thread-device.c`
- Purpose: device-ID-specific wrapper around the generic thread registry.
- Key symbols/configuration: single global `device_id_thread_registry`; APIs `vdo_register_thread_device_id`, `vdo_unregister_thread_device_id`, `vdo_get_thread_device_id`, `vdo_initialize_thread_device_registry`.
- Dependencies/integration: entirely built on `thread-registry.h`; provides a thread-local device-id lookup service likely used for per-device context in logs or callbacks.
- Risks/study notes: registration lifetime is manual. Failing to unregister leaves stale associations until thread exit or overwrite.

## `sources/bpf-next/drivers/md/dm-vdo/thread-device.h`
- Purpose: public declarations for device-id thread registration helpers.
- Key symbols/configuration: registration, unregistration, lookup, and registry initialization prototypes.
- Dependencies/integration: thin API layer over the generic registry.
- Risks/study notes: no extra policy here; behavior is defined by `thread-registry.c`.

## `sources/bpf-next/drivers/md/dm-vdo/thread-registry.c`
- Purpose: generic current-thread-to-pointer registry with safe concurrent lookup.
- Key symbols/configuration: `vdo_initialize_thread_registry`, `vdo_register_thread`, `vdo_unregister_thread`, `vdo_lookup_thread`; update path uses `spin_lock`, lookup uses RCU list traversal keyed by `current`.
- Dependencies/integration: uses kernel RCU/list primitives and `permassert.h`; reused by `thread-device.c` and likely other per-thread registries.
- Risks/study notes: caller owns `struct registered_thread` storage and must keep it alive through unregister plus the post-`synchronize_rcu()` window. Duplicate registration by the same task is tolerated but asserted as unexpected.

## `sources/bpf-next/drivers/md/dm-vdo/thread-registry.h`
- Purpose: defines the generic thread registry types and API.
- Key symbols/configuration: `struct thread_registry` (`list_head` + `spinlock_t`) and `struct registered_thread` (`links`, `pointer`, `task`).
- Dependencies/integration: low-level utility used by thread-scoped services.
- Risks/study notes: the stored `pointer` is untyped `const void *`, so type discipline is entirely at call sites.

## `sources/bpf-next/drivers/md/dm-vdo/thread-utils.c`
- Purpose: kernel-thread creation/join utility with VDO-specific naming and bookkeeping.
- Key symbols/configuration: `struct thread`, `thread_starter`, `vdo_create_thread`, `vdo_join_threads`, global `thread_list` and `thread_mutex`. `thread_starter` registers an allocating-thread context before invoking the user callback.
- Dependencies/integration: uses `kthread_run`, completions, mutex/hlist, `memory-alloc.h`, `logger.h`, and an external allocating-thread registry API (`vdo_register_allocating_thread`/`vdo_unregister_allocating_thread`).
- Risks/study notes: thread naming preserves a `prefix:` convention from `current->comm`. `vdo_join_threads()` blocks in an interruptible wait loop and only removes bookkeeping after completion. `vdo_initialize_threads_mutex()` initializes the mutex but not the hlist head in this file; that initialization likely occurs elsewhere or relies on static zero state.

## `sources/bpf-next/drivers/md/dm-vdo/thread-utils.h`
- Purpose: declares the thread utility API.
- Key symbols/configuration: opaque `struct thread`; `vdo_initialize_threads_mutex`, `vdo_create_thread`, `vdo_join_threads`.
- Dependencies/integration: thin facade over the implementation.
- Risks/study notes: header exposes no cancellation or stop API; created threads are expected to run to self-completion and then be joined.

## `sources/bpf-next/drivers/md/dm-vdo/time-utils.h`
- Purpose: simple time helpers for nanosecond/microsecond/second conversions.
- Key symbols/configuration: `ktime_to_seconds`, `current_time_ns(clockid_t)`, `current_time_us()`.
- Dependencies/integration: wraps `ktime_get_ns()` and `ktime_get_real_ns()` from kernel time APIs.
- Risks/study notes: `current_time_us()` uses realtime, not monotonic time; that matters if callers compare intervals across wall-clock changes.

## `sources/bpf-next/drivers/md/dm-vdo/types.h`
- Purpose: foundational type/enum/struct header for dm-vdo. It defines core scalar aliases, persisted enums, configuration structs, async completion objects, and the `vio` I/O wrapper.
- Key symbols/configuration: persistent/stateful enums (`vdo_state`, `journal_operation`, `partition_id`, `vdo_metadata_type`, `block_mapping_state`); config structs (`slab_config`, `thread_count_config`, `device_config`); async primitives (`vdo_completion`, `vdo_action_fn`, completion priorities); I/O primitive `struct vio`.
- Dependencies/integration: includes Linux bio/block/DM headers and `funnel-queue.h`; nearly every file in this subset depends on it, and `slab-depot.c` relies on both the persisted enums and the completion/vio execution model.
- Risks/study notes: several comments explicitly mark persisted or memcmp’d layouts, so field order and enum values are ABI/on-disk sensitive. Small integer typedefs like `thread_id_t`, `zone_count_t`, and `slab_count_t` bound scale assumptions throughout the subsystem.
