# Research: sources/bpf-next/drivers/md/dm-thin-metadata.h

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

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
