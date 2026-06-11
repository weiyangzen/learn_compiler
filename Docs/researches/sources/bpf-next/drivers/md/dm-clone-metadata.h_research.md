# Research: sources/bpf-next/drivers/md/dm-clone-metadata.h

Source group: `group-002077-ea39303db7b1`
Grouped report: `Docs/researches/groups/group-002077-ea39303db7b1_research.md`

## `sources/bpf-next/drivers/md/dm-clone-metadata.h`
Purpose: public metadata API for `dm-clone-target.c`. It documents the lifecycle, commit model, read-only transitions, hydration queries, and metadata sizing constants.

Important symbols/configuration:
- Constants: `DM_CLONE_METADATA_BLOCK_SIZE`, `DM_CLONE_METADATA_MAX_SECTORS`, warning threshold `DM_CLONE_METADATA_MAX_SECTORS_WARNING`, `SPACE_MAP_ROOT_SIZE`.
- Opaque handle: `struct dm_clone_metadata`.
- Mutators: `dm_clone_set_region_hydrated()`, `dm_clone_cond_set_range()`.
- Transactional APIs: `dm_clone_metadata_pre_commit()`, `dm_clone_metadata_commit()`, `dm_clone_metadata_abort()`.
- Mode controls: `dm_clone_metadata_set_read_only()`, `dm_clone_metadata_set_read_write()`.
- Query helpers: hydration completion/range/next-unhydrated/metadata space usage.

Dependencies:
- Depends on persistent-data headers for block-size and metadata sizing constants.

Integration role:
- Serves as the narrow contract between clone target logic and metadata persistence.
- The comments encode concurrency rules that the target must honor, especially around interrupt safety and read-only transitions.

Risks:
- The API has mixed context guarantees: `dm_clone_set_region_hydrated()` is interrupt-safe, `dm_clone_cond_set_range()` is explicitly not safe with interrupts disabled.
- The header documents ordering assumptions around read-only mode and reload; misuse in callers can desynchronize `region_map`.

Study notes:
- The two-phase commit description here is the best high-level summary for the metadata design.
- Pay attention to which functions may block versus which only take spinlocks.
