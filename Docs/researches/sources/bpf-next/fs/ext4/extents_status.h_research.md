# Research: sources/bpf-next/fs/ext4/extents_status.h

Source group: `group-003569-d56bade09a80`
Grouped report: `Docs/researches/groups/group-003569-d56bade09a80_research.md`

## `sources/bpf-next/fs/ext4/extents_status.h`
Purpose: shared definitions for the extent-status subsystem: bit encoding, core structs, inline status helpers, and exported API declarations.

Important symbols and configuration:
- Bit packing into `extent_status.es_pblk`: `ES_SHIFT`, `ES_MASK`, `EXTENT_STATUS_*`, `ES_TYPE_MASK`, `ES_TYPE_VALID()`.
- Core structs: `extent_status`, `ext4_es_tree`, `ext4_es_stats`, `pending_reservation`, `ext4_pending_tree`.
- Inline classifiers and mutators: `ext4_es_status()`, `ext4_es_type()`, `ext4_es_is_*()`, `ext4_es_set/clear_referenced()`, `ext4_es_pblock()`, `ext4_es_store_pblock()`, `ext4_es_store_pblock_status()`.
- Public API surface for insert/cache/remove/lookup/scan/shrinker/pending operations.

Dependencies:
- Assumes `ext4_fsblk_t` has enough high bits to store status flags; the `.c` side enforces this with `BUILD_BUG_ON(ES_SHIFT < 48)`.
- Tied to RB-tree-based implementations and ext4 inode/sb types defined elsewhere.

Integration role:
- This header defines the contract used by both the extent-tree code (`extents.c`) and the status-cache implementation (`extents_status.c`).
- The packed-flag design lets one field carry both physical block identity and in-memory state, minimizing object size.

Risks and study notes:
- Status bits are mutually exclusive except `REFERENCED`; callers must not compose multiple type bits.
- `~ES_MASK` is used as a sentinel physical value for non-mapped states such as delayed/hole; readers need to use helpers like `ext4_es_show_pblock()`.
- The most important conceptual split is: on-disk extents live elsewhere; `extent_status` is purely in-memory cached/accounting state.
