# Research: sources/bpf-next/fs/btrfs/tests/extent-buffer-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/extent-buffer-tests.c`
- Purpose: tests leaf item splitting via `btrfs_split_item()` using a manually constructed dummy extent buffer.
- Important symbols: `test_btrfs_split_item()` inserts a single `BTRFS_EXTENT_CSUM_KEY` item containing `"mary had a little lamb"`, splits it once at byte 17 and again at byte 4, then verifies keys, sizes, and payload slices across slots with `btrfs_item_key_to_cpu()`, `btrfs_item_size()`, and `read_extent_buffer()`.
- Dependencies: relies on dummy fs/root/path helpers, `alloc_dummy_extent_buffer()`, leaf-item insertion helper `btrfs_setup_item_for_insert()`, and on-disk accessor helpers from `accessors.h`.
- Integration role: isolates leaf-item mutation logic without tree balancing or transaction complexity, asserting correct in-leaf memmove/key-offset behavior.
- Risks: only covers the easy case where the leaf has enough space and no node split is needed; passing `NULL` trans handles is valid only because of that constrained setup.
- Study notes: useful for understanding how item split offsets change both key offsets and payload slices. The second split intentionally exercises internal memmove of existing items.
