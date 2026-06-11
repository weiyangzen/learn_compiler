# Research: sources/bpf-next/fs/ocfs2/slot_map.c

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/slot_map.c`
- Purpose: Manages the cluster slot map that assigns node numbers to OCFS2 slots, including old and extended on-disk formats, in-memory caching, refresh, claim, and release.
- Important symbols: `struct ocfs2_slot_info` caches the slot-map inode, mapped blocks, and decoded slot array; `ocfs2_update_slot_info_old()` / `_extended()` decode on-disk formats; `ocfs2_refresh_slot_info()` rereads all slot-map blocks with validation; `ocfs2_update_disk_slot()` writes a changed slot back; `ocfs2_init_slot_info()` maps the system file into memory; `ocfs2_find_slot()` claims a slot for the current node, preferring an existing or preferred slot; `ocfs2_put_slot()` clears and persists the slot during teardown.
- Dependencies/configuration: Uses `ocfs2_uses_extended_slot_map(osb)` to choose format, extent mapping to locate slot-map blocks, `osb->osb_lock` for in-memory serialization, and direct block writes for persistence.
- Integration role: Central mount-time cluster membership bookkeeping. Many other OCFS2 per-slot system files depend on a stable `osb->slot_num`.
- Risks: In-memory and on-disk slot state can diverge if the writeback of a newly claimed slot fails; the code explicitly invalidates the local cached slot on write failure to avoid clobbering another node later; old-format updates rewrite the whole slot block, not just one slot.
- Study notes: The main lifecycle is `ocfs2_init_slot_info()` -> `ocfs2_find_slot()` on mount, periodic `ocfs2_refresh_slot_info()` when needed, then `ocfs2_put_slot()` on unmount.
