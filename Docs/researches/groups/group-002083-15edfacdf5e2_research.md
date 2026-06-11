## `sources/bpf-next/drivers/md/dm-thin-metadata.c`
Purpose: core metadata engine for device-mapper thin provisioning. It owns on-disk superblock layout, opens/formats metadata devices, manages transactional btrees/space maps, tracks thin devices, and exposes the metadata API used by the thin target.

Important symbols/configuration:
- `struct thin_disk_superblock` is the on-disk ABI: magic/version, transaction id, held snapshot root, two serialized space-map roots, mapping roots, block sizes, feature flags. `BUILD_BUG_ON(sizeof(...) > 512)` enforces atomic-sector write assumptions.
- `struct dm_pool_metadata` is the in-memory pool state: block manager, metadata/data space maps, blocking and non-blocking transaction managers, multiple `dm_btree_info` views, `root_lock`, `time`, roots, transaction id, reserve accounting, `fail_io` and `in_service`.
- `struct dm_thin_device` caches per-thin metadata state in memory, including `mapped_blocks`, creation/snapshot timestamps, and change/abort flags.
- `pack_block_time()` packs a 40-bit data block and 24-bit timestamp into the leaf value stored in mapping btrees; `unpack_block_time()` reverses it. Snapshot sharing logic depends on that 24-bit time field.
- `sb_validator` validates superblock blocknr/magic/checksum; `__superblock_all_zeroes()` distinguishes formatted vs empty metadata devices.
- `__setup_btree_details()` configures four btree views: full 2-level mapping tree, non-blocking lookup tree, top-level device-root tree, bottom-level mapping tree, plus the device-details tree.
- Transactions are bounded by `__begin_transaction()` and `__commit_transaction()`. Commit order is details writeback -> data space-map commit -> TM pre-commit -> cached space-map roots -> superblock write -> TM commit.
- Metadata snapshots use `held_root` in the live superblock to publish a copy of the superblock with referenced trees refcounted and space-map roots zeroed.

Dependencies:
- Persistent-data libraries: `dm-btree`, `dm-space-map`, `dm-space-map-disk`, `dm-transaction-manager`, `dm-block-manager`.
- Kernel block-device and synchronization primitives: `block_device`, rwsems, lists, workqueue-visible read-only toggles.
- Public API contract in `dm-thin-metadata.h`.

Integration role:
- Serves as the persistence layer behind `dm-thin.c`.
- Encapsulates device creation/deletion, snapshot creation, per-block mapping insert/remove/find, metadata snapshots for userspace, device resizing, and metadata state flags such as `THIN_METADATA_NEEDS_CHECK_FLAG`.

Risks:
- `pack_block_time()` only allocates 24 bits for time; very large transaction counts can wrap and intentionally accept imperfect shared-block detection.
- Several rollback/error paths set `fail_io`; once reopen-on-abort fails, only close remains valid.
- `__remove_range()` temporarily removes a thin’s mapping-root entry, mutates the sub-btree, then reinserts it; failures here are sensitive because refcounts and roots must stay coherent.
- Metadata close commits unless block manager is read-only; unexpected close paths can persist pending changes.

Study notes:
- Trace the lifecycle `dm_pool_metadata_open()` -> `__create_persistent_data_objects()` -> `__begin_transaction()` -> mutators -> `dm_pool_commit_metadata()` / `dm_pool_abort_metadata()`.
- Snapshot semantics are split between timestamp-based sharing detection and explicit btree/node refcounting via TM/space-map helpers.
- `pmd_write_lock()` marks the pool `in_service`; `pmd_write_lock_in_core()` intentionally avoids that for internal-only operations like commit.

## `sources/bpf-next/drivers/md/dm-thin-metadata.h`
Purpose: public interface for the thin metadata engine, plus thin-metadata constants and feature-flag definitions.

Important symbols/configuration:
- `THIN_METADATA_BLOCK_SIZE`, `THIN_METADATA_MAX_SECTORS`, and `THIN_METADATA_MAX_SECTORS_WARNING` tie thin metadata sizing to metadata space-map limits.
- `THIN_METADATA_NEEDS_CHECK_FLAG` is the exposed superblock flag for repair-required state.
- `dm_thin_id` is a `uint64_t`, though `dm-thin.c` later restricts target-facing IDs to 24 bits.
- Feature support masks `THIN_FEATURE_COMPAT_SUPP`, `THIN_FEATURE_COMPAT_RO_SUPP`, `THIN_FEATURE_INCOMPAT_SUPP` are all `0UL` here, so any nonzero on-disk optional feature bits are rejected.
- Declares full metadata control surface: pool open/close/commit/abort, device create/delete/open/close, lookup/insert/remove, sharing and free-space queries, resize, read-only transitions, metadata snapshots, threshold registration, needs-check updates, and pre-commit callback registration.
- `struct dm_thin_lookup_result` exposes `block` plus `shared`.

Dependencies:
- Pulls in block-manager and space-map types from persistent-data headers.
- Used directly by `dm-thin.c`.

Integration role:
- Defines the interface boundary between the thin target and metadata subsystem.
- Carries user-visible semantics in comments, especially for snapshot behavior, commit/abort, and lookup return codes.

Risks:
- Header comments say “Opening the same device more than once will fail with `-EBUSY`”, but `__open_device()` in the implementation allows reopening the same in-memory thin and increments `open_count`; callers need the implementation semantics, not just the comment.
- Since feature masks are all zero, forward-compatible on-disk feature introduction requires coordinated header changes.

Study notes:
- Use this header as the API map, then match each declaration to the implementation in `dm-thin-metadata.c`.
- The comments around metadata snapshots and abort semantics are important for understanding `dm-thin.c` recovery paths.

## `sources/bpf-next/drivers/md/dm-thin.c`
Purpose: full device-mapper thin-pool and thin target implementation. It translates bio traffic into thin metadata operations, copy-on-write behavior, discard handling, commit scheduling, pool mode transitions, control messages, and target registration.

Important symbols/configuration:
- Tunables: `COMMIT_PERIOD`, `NO_SPACE_TIMEOUT_SECS`, `DATA_DEV_BLOCK_SIZE_*`, `MAX_DEV_ID`, mapping pool sizes, and module parameter `no_space_timeout`.
- `enum pool_mode` is the central runtime state machine: `PM_WRITE`, `PM_OUT_OF_DATA_SPACE`, `PM_OUT_OF_METADATA_SPACE`, `PM_READ_ONLY`, `PM_FAIL`.
- `struct pool_features` controls zeroing, discard behavior, and queue-vs-error behavior on no-space.
- `struct pool` is the shared state for a thin-pool: metadata handle, devices, deferred/prison infrastructure, workqueue, prepared mappings/discards, flush batching, throttling, mode-dependent function pointers, and active thin list.
- `struct thin_c` is per-thin target state: bound pool, `dm_thin_device`, optional external origin, deferred bios/cells, requeue mode, lifetime/refcounting.
- `struct dm_thin_new_mapping` models an asynchronously prepared mapping or discard operation, including quiesce/copy/zero completion accounting.
- Fast-path mapping uses `thin_bio_map()`: detain virtual cell, nonblocking metadata lookup, direct remap if possible, otherwise defer to worker.
- Worker path (`do_worker()`) drains prepared mappings, prepared discards, and deferred bios, with periodic metadata prefetch and throttle updates.
- Commit policy: explicit flush-triggered commit batching plus periodic commit if metadata changed and `COMMIT_PERIOD` elapsed.
- Control path: pool target supports `create_thin`, `create_snap`, `delete`, `set_transaction_id`, `reserve_metadata_snap`, `release_metadata_snap`.

Dependencies:
- Metadata API from `dm-thin-metadata.h`.
- Device-mapper core, bio prison v1, deferred sets, kcopyd, dm-io, workqueues, RCU, rbtree, block-layer flush/discard helpers.
- Uevent/table interactions are via DM core, not directly via `dm-uevent.c` here.

Integration role:
- `thin-pool` target owns metadata/data devices and exposes pool management/status.
- `thin` target maps per-device I/O through the shared pool object.
- Bridges persistent metadata with runtime I/O ordering: bio prison serializes conflicting regions, deferred sets coordinate shared-read and all-I/O quiescing, kcopyd handles copy/zero work, and metadata commits are synchronized with data-device flushes.

Risks:
- Correctness depends on subtle ordering between prison cells, deferred sets, kcopyd completion, and metadata insertion/removal; regressions here can create stale mappings or write races.
- `metadata_operation_failed()` aborts the transaction and sets needs-check, then forces read-only/fail transitions; many code paths assume those transitions happen promptly.
- Out-of-space handling deliberately degrades behavior over time: queueing first, then optional timeout-based switch to `error_if_no_space`.
- Snapshot/shared-block logic relies on metadata timestamps from `dm-thin-metadata.c`; comments acknowledge intentional overestimation of sharing after some writes.
- The pool object is globally keyed and refcounted; pool/thin lifetime safety depends on mutex + RCU + completion coordination.

Study notes:
- Read in layers: target construction (`pool_ctr`/`thin_ctr`), fast map path (`thin_bio_map`), worker path (`process_*` functions), then mode/error handling (`set_pool_mode`, `metadata_operation_failed`, `abort_transaction`).
- `metadata_pre_commit_callback()` is critical: data device flush must precede metadata commit to avoid exposing mappings to unwritten data.
- The function-pointer switching in `set_pool_mode()` is the main behavioral pivot; it rewires read/write/discard handling instead of branching everywhere.

## `sources/bpf-next/drivers/md/dm-uevent.c`
Purpose: device-mapper uevent construction and dispatch for path-related target events.

Important symbols/configuration:
- `_dm_uevent_type_names[]` maps `enum dm_uevent_type` to `kobject_action` and `DM_ACTION` strings; only `PATH_FAILED` and `PATH_REINSTATED` are defined here.
- `struct dm_uevent` packages mapped-device pointer, action, uevent environment, queue link, and copied DM name/UUID buffers.
- `_dm_event_cache` is a slab cache for `struct dm_uevent`.
- `dm_build_path_uevent()` builds a queued event with `DM_TARGET`, `DM_ACTION`, `DM_SEQNUM`, `DM_PATH`, and `DM_NR_VALID_PATHS`.
- `dm_send_uevents()` finalizes per-event `DM_NAME`/`DM_UUID`, sends `kobject_uevent_env()`, then frees the event.
- `dm_path_uevent()` is the public constructor/queue helper.

Dependencies:
- DM core helpers from `dm.h` and `dm-uevent.h`, especially `dm_next_uevent_seq`, `dm_copy_name_and_uuid`, and `dm_uevent_add`.
- Kernel kobject uevent APIs and slab allocator.

Integration role:
- Decouples event creation from send time: targets can queue DM path events, later flushed by core code that knows the proper `kobject`.
- Preserves per-event metadata even if the mapped device name/uuid must be copied late.

Risks:
- Event creation uses `GFP_ATOMIC`; allocation failure drops the event.
- If `dm_copy_name_and_uuid()` fails because the device is disappearing, the event is silently discarded after an informational log.
- `dm_build_path_uevent()` collapses all add-var failures into `-ENOMEM`, even if underlying failure reasons differ.

Study notes:
- This file is small but important for DM userspace integration; focus on how environment variables are constructed and when they are populated.
- The event list ownership model is simple: queued `elist` nodes are consumed exactly once by `dm_send_uevents()`.

## `sources/bpf-next/drivers/md/dm-uevent.h`
Purpose: public declarations and config-guarded stubs for DM uevent support.

Important symbols/configuration:
- `enum dm_uevent_type` currently exposes only `DM_UEVENT_PATH_FAILED` and `DM_UEVENT_PATH_REINSTATED`.
- Under `CONFIG_DM_UEVENT`, declares init/exit/send/path-queue functions.
- Without `CONFIG_DM_UEVENT`, provides no-op inline stubs so callers do not need their own `#ifdef`s.

Dependencies:
- Depends on list/kobject/target types via callers and included headers elsewhere.

Integration role:
- Narrow interface for optional DM uevent support.
- Keeps call sites stable across config permutations.

Risks:
- Enum order must stay aligned with `_dm_uevent_type_names[]` indexing in `dm-uevent.c`.
- No-op stubs mean missing config silently disables event delivery; callers cannot distinguish “feature compiled out” from “no events occurred”.

Study notes:
- This header is straightforward; the main detail worth tracking is the compile-time stub pattern.

## `sources/bpf-next/drivers/md/dm-unstripe.c`
Purpose: simple DM target that maps a linear logical view onto one stripe position of an already-striped underlying device by skipping over the other stripes.

Important symbols/configuration:
- `struct unstripe_c` stores underlying device, stripe geometry, selected stripe index, computed offset/width, and chunk-size shift optimization.
- Target arguments: `<number of stripes> <chunk size> <stripe #> <dev_path> <offset>`.
- `unstripe_ctr()` validates arguments, opens the underlying device, computes `unstripe_offset` and `unstripe_width`, verifies target length is divisible by chunk size, and sets max I/O length to one chunk.
- `map_to_core()` performs the key address translation: convert logical sector to chunk-row index, skip `unstripe_width` sectors per row, and add selected-stripe offset.
- `unstripe_map()` remaps the bio to the underlying device plus `physical_start`.
- `unstripe_io_hints()` sets `limits->chunk_sectors`.

Dependencies:
- DM core target APIs only; no metadata or async machinery.
- Uses `is_power_of_2`, `fls`, `sector_div`, device open/close helpers.

Integration role:
- Registers a standalone `unstriped` target (`module_dm(unstripe)`).
- Acts as a geometry-transform layer for existing striped storage.

Risks:
- Validation allows `uc->unstripe == uc->stripes` when `stripes > 1` because the check is `>` instead of `>=`; the error message suggests the intended valid range is inclusive of 0 and exclusive of stripe count.
- `chunk_shift` optimization is only enabled for power-of-two chunk sizes; otherwise `sector_div` is used on the hot path.
- Correctness assumes the underlying layout really matches the given stripe geometry.

Study notes:
- This file is self-contained; the core to verify is the mapping math in `map_to_core()`.
- Compare constructor argument validation with the emitted table status to understand the external ABI.

## `sources/bpf-next/drivers/md/dm-vdo/Kconfig`
Purpose: Kconfig entry for the VDO DM target.

Important symbols/configuration:
- `config DM_VDO` is a tristate named “VDO: deduplication and compression target”.
- Hard dependency on `64BIT` and `BLK_DEV_DM`.
- Selects `DM_BUFIO`, `LZ4_COMPRESS`, `LZ4_DECOMPRESS`, and `MIN_HEAP`.

Dependencies:
- Build-time only; defines whether `dm-vdo` objects from the adjacent `Makefile` are compiled.

Integration role:
- Exposes the feature to kernel config and ensures prerequisite subsystems/libraries are enabled.
- Help text states the module name is `dm-vdo`.

Risks:
- 64-bit-only constraint is explicit; no fallback exists for 32-bit builds in this subset.
- `select` pulls in compression and heap helpers transitively, so config changes affect other subsystems’ build graph.

Study notes:
- Useful as the top-level entry point for understanding why the VDO code exists and what capabilities it claims in-tree.

## `sources/bpf-next/drivers/md/dm-vdo/Makefile`
Purpose: build manifest for the `dm-vdo` module and its internal include path setup.

Important symbols/configuration:
- `ccflags-y := -I$(src) -I$(src)/indexer` makes local and `indexer/` headers directly includable.
- `obj-$(CONFIG_DM_VDO) += dm-vdo.o` ties module build to `CONFIG_DM_VDO`.
- `dm-vdo-objs := ...` enumerates the module’s translation units, including many core files plus `indexer/*`.

Dependencies:
- Consumes `CONFIG_DM_VDO` from `Kconfig`.
- Implies `dm-vdo.o` is a multi-object aggregate module.

Integration role:
- Defines compilation unit boundaries and reveals subsystem structure: action/admin/completion/state, data/physical/logical zones, journal/repair, and a distinct `indexer` subtree.

Risks:
- Include-path broadening can hide header layering issues because files can include siblings without explicit relative paths.
- Object ordering usually should not matter, but this list is still the source-of-truth for what ships in the module.

Study notes:
- Even without opening other VDO files, this Makefile is a useful architecture map.
- The presence of `dm-vdo-target.o` suggests DM target registration lives outside the subset shown here.

## `sources/bpf-next/drivers/md/dm-vdo/action-manager.c`
Purpose: generic asynchronous action scheduler for VDO multi-zone components. It serializes operations per context, runs optional preamble and conclusion callbacks on an initiator thread, and applies a zone action across all zones one at a time via completions.

Important symbols/configuration:
- `struct action` stores one scheduled operation: admin-state code, preamble, per-zone function, conclusion, optional context, optional parent completion, and pointer to the alternate slot.
- `struct action_manager` owns one reusable `vdo_completion`, an `admin_state`, exactly two action slots, zone count, thread-routing callbacks, initiator thread ID, and context.
- `vdo_make_action_manager()` initializes the two-slot ring, admin state, and completion type `VDO_ACTION_COMPLETION`.
- Scheduling policy is intentionally small-buffered: only current action plus at most one pending action. If both slots are in use, callers get `VDO_COMPONENT_BUSY`.
- `launch_current_action()` starts the admin-state operation, sets up completion routing either directly to conclusion or through per-zone callbacks, then invokes the preamble.
- `apply_to_zone()` increments `acting_zone`, schedules either the next zone or the final conclusion requeue, then calls the zone action on the zone thread.
- `finish_action_callback()` clears the finished slot, advances to the next slot, runs the conclusion, finishes the admin-state operation, notifies the parent completion, and optionally launches the next pending/default action.
- Default fillers: `no_default_action`, `no_preamble`, `no_conclusion`.

Dependencies:
- VDO infrastructure: `admin-state`, `completion`, `status-codes`, `memory-alloc`, `types`, `vdo`.
- Thread affinity and completion helpers such as `vdo_prepare_completion_for_requeue`, `vdo_run_completion`, `vdo_continue_completion`.

Integration role:
- Provides reusable orchestration for zone-spanning admin operations elsewhere in VDO.
- Couples scheduling with `admin_state`, so an action is also an administrative state transition.

Risks:
- Only two slots exist; bursts of admin requests beyond one pending operation are rejected rather than queued.
- Lifetime is delicate: `finish_action_callback()` copies the current `struct action` by value before running conclusion/parent completion because either may free the manager.
- Error propagation uses `preserve_error()` and completion parent result forwarding; incorrect completion reuse elsewhere would be easy to break.

Study notes:
- The completion requeue flow is the main thing to understand: preamble on initiator thread, zone callbacks hopping across zone threads, then conclusion back on initiator thread.
- `vdo_schedule_default_action()` only runs while manager state is exactly normal operation.

## `sources/bpf-next/drivers/md/dm-vdo/action-manager.h`
Purpose: public interface and callback type definitions for the VDO action manager.

Important symbols/configuration:
- Defines callback signatures:
  - `vdo_zone_action_fn`
  - `vdo_action_preamble_fn`
  - `vdo_action_conclusion_fn`
  - `vdo_action_scheduler_fn`
  - `vdo_zone_thread_getter_fn`
- Declares opaque `struct action_manager`.
- Exposes constructors, current-operation/context getters, default-action scheduling, and the three scheduling entry points:
  - `vdo_schedule_action()`
  - `vdo_schedule_operation()`
  - `vdo_schedule_operation_with_context()`

Dependencies:
- Includes `admin-state.h` and `types.h`, so callers see admin-state codes and thread/zone types.

Integration role:
- Defines the abstraction boundary for multi-zone admin orchestration in VDO.
- Documents the sequencing contract and the “single active + one pending” scheduling model in comments.

Risks:
- API documentation says at least one of preamble/action/conclusion must be non-NULL, but that contract is enforced by caller discipline rather than visible checks in the implementation.
- Since action submission must come from a single initiator thread, misuse by callers can violate assertions.

Study notes:
- Read this header first for the mental model, then `action-manager.c` for slot management and completion choreography.

## `sources/bpf-next/drivers/md/dm-vdo/admin-state.c`
Purpose: implementation of the VDO administrative state machine and helpers for starting/finishing operations, drains, loads, and resume flows with completion notification.

Important symbols/configuration:
- Declares many singleton `admin_state_code` objects and exports them as pointers, e.g. `VDO_ADMIN_STATE_NORMAL_OPERATION`, `...OPERATING`, `...SUSPENDING`, `...SUSPENDED`, `...RESUMING`, etc.
- Each state code carries boolean traits: `normal`, `draining`, `loading`, `quiescing`, `quiescent`, `operating`.
- `get_next_state()` encodes legal transitions from current state + requested operation to the completion state, returning `NULL` when invalid.
- `begin_operation()` is the core state transition gate: validates requested transition, ensures no existing waiter, installs waiter and `next_state`, marks current state as the operation, optionally runs an initiator callback, and handles immediate-completion cases.
- `vdo_finish_operation()` completes the current operation, moves to `next_state` after the initiator phase, and notifies the waiter.
- Higher-level wrappers specialize behavior:
  - drain: `vdo_start_draining()`, `vdo_finish_draining*()`
  - load: `vdo_start_loading()`, `vdo_finish_loading*()`
  - resume: `vdo_start_resuming()`, `vdo_finish_resuming*()`
  - generic op: `vdo_start_operation*()`
- `check_code()` centralizes type checks and error completion notification.

Dependencies:
- Uses VDO logging, completion, error/status codes, allocation helpers, and basic types.
- Public structure definitions live in `admin-state.h`.

Integration role:
- Provides the state-transition backbone used by the action manager and presumably broader VDO lifecycle code.
- Encodes policy about which operations are legal from which administrative states.

Risks:
- State encoding is pointer-identity based for many transitions (`operation == VDO_ADMIN_STATE_SAVING`, etc.), so singleton identity must remain stable.
- `begin_operation()` rejects new operations when `state->waiter` is non-NULL; waiter lifecycle bugs would stall future admin work.
- Some invalid-state paths both log and complete the waiter, so callers should avoid double-reporting.

Study notes:
- `get_next_state()` is the most important function for reasoning about legal transitions.
- The `starting`/`complete` flags handle the case where an initiator callback synchronously completes its own operation before `begin_operation()` fully unwinds.

## `sources/bpf-next/drivers/md/dm-vdo/admin-state.h`
Purpose: public definitions for VDO administrative states, their trait bits, and operation helper APIs.

Important symbols/configuration:
- `struct admin_state_code` defines the state taxonomy using flags rather than an enum.
- Extern pointers expose all named singleton states used across VDO.
- `struct admin_state` tracks current and next state, pending waiter completion, and initiator bookkeeping flags `starting`/`complete`.
- Inline helpers expose common predicates such as `vdo_is_state_normal()`, `...draining()`, `...loading()`, `...quiescent()`, `...resuming()`, and `vdo_is_state_clean_load()`.
- Declares the various start/finish APIs for load, resume, drain, and generic operations.

Dependencies:
- Includes `completion.h` and `types.h`.
- Consumed by `admin-state.c` and `action-manager.*`.

Integration role:
- Serves as the public state-machine contract for VDO subsystems.
- The inline predicates are intended to keep callers from peeking into raw state fields.

Risks:
- `current_state` is manipulated via `READ_ONCE`/`WRITE_ONCE`, but the rest of `struct admin_state` is not obviously protected here; callers need proper threading discipline from surrounding code.
- Because many helpers compare pointer identity against exported singleton objects, substituting dynamically allocated state descriptors would not work.

Study notes:
- The header shows the conceptual model clearly: state codes are descriptors with traits, while `admin_state` is mutable runtime state.
- Pair these declarations with `admin-state.c` to see which trait combinations actually matter for allowed transitions.
