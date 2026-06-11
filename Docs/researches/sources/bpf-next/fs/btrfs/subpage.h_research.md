# Research: sources/bpf-next/fs/btrfs/subpage.h

Source group: `group-003544-3d0d1f0c2ced`
Grouped report: `Docs/researches/groups/group-003544-3d0d1f0c2ced_research.md`

## `sources/bpf-next/fs/btrfs/subpage.h`
Purpose: public declarations and inline policy helpers for Btrfs subpage support.

- Important symbols/configuration:
  anonymous enum `btrfs_bitmap_nr_*` defines bitmap lanes: `uptodate`, `dirty`, `writeback`, `ordered`, `checked`, `locked`; comments explain lifecycle and planned deprecation for some flags.
  `struct btrfs_folio_state` stores the spinlock plus either metadata `eb_refs` or data `nr_locked`, followed by a flexible bitmap array.
  `enum btrfs_folio_type` distinguishes metadata vs data handling.
  `btrfs_meta_is_subpage()` decides metadata subpage mode via `nodesize < PAGE_SIZE`.
  `btrfs_is_subpage()` decides general subpage mode via `sectorsize < folio_size(folio)` and asserts mapped folios belong to data inodes.
  `DECLARE_BTRFS_SUBPAGE_OPS` publishes the large family of `subpage`, `folio`, `folio_clamp`, and `meta_folio` helpers.
  `btrfs_folio_clamp_finish_io()` is a compact cleanup helper for error paths.
- Dependencies visible here:
  kernel spinlock/atomic/sizes APIs and Btrfs inode types.
- Integration role:
  provides the API contract consumed by extent I/O, metadata I/O, and writeback code when operating on sectors smaller than folios.
- Risks:
  callers must choose the right helper family: `subpage_*` assumes attached state and in-folio range; `folio_*` handles mixed cases; metadata must use `meta_folio_*`.
  `btrfs_is_subpage()` asserts mapped folios are data inodes, so misuse on mapped metadata folios would be a correctness bug.
- Study notes:
  the comments define the intended call-site contract; those distinctions matter more than the prototypes themselves.
