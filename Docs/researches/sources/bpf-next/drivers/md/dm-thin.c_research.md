# Research: sources/bpf-next/drivers/md/dm-thin.c

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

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
