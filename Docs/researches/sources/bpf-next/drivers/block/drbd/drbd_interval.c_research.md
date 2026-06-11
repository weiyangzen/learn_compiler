# Research: sources/bpf-next/drivers/block/drbd/drbd_interval.c

Source group: `group-001061-7f251f86db20`
Grouped report: `Docs/researches/groups/group-001061-7f251f86db20_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_interval.c`
Purpose: augmented rbtree implementation for sector intervals used to detect overlapping IO and track pending local/peer requests efficiently.

- Important symbols:
  - `struct drbd_interval` fields are interpreted here as `[sector, sector + size/512)`.
  - `RB_DECLARE_CALLBACKS_MAX(..., end, NODE_END)` maintains subtree max-end augmentation.
  - `drbd_insert_interval()`: inserts while updating cached `end`; breaks ties on pointer address when sectors match.
  - `drbd_contains_interval()`: safe membership test that does not dereference `interval` until it is proven to be the exact tree node.
  - `drbd_remove_interval()`: skips empty nodes to avoid repeated removal.
  - `drbd_find_overlap()` / `drbd_next_overlap()`: find first and subsequent overlaps in sorted order.
- Dependencies:
  - Uses `linux/rbtree_augmented.h` and the `drbd_interval` layout from `drbd_interval.h`.
  - Depends on sector size granularity being 512-byte aligned; enforced with `BUG_ON(!IS_ALIGNED(size, 512))`.
- Integration role:
  - Backing data structure for `drbd_device.read_requests` and `drbd_device.write_requests` declared in `drbd_int.h`.
  - Supports conflict detection / waiting logic for request coordination and activity-log handling elsewhere in DRBD.
- Risks:
  - Pointer-address tie-breaking means the tree ordering is stable only for live objects; callers must not assume uniqueness by sector alone.
  - `BUG_ON` turns misaligned sizes into kernel crashes, so callers must sanitize request sizes first.
  - Removal relies on `RB_EMPTY_NODE` state; double-remove bugs would otherwise corrupt the tree.
- Study notes:
  - The key optimization is the augmented `end` field: left subtree pruning in `drbd_find_overlap()` avoids full scans.
  - `drbd_next_overlap()` assumes overlapping nodes reachable via `rb_next()` remain ordered by sector; this matches the insertion ordering.
