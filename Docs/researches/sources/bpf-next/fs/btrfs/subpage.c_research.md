# Research: sources/bpf-next/fs/btrfs/subpage.c

Source group: `group-003544-3d0d1f0c2ced`
Grouped report: `Docs/researches/groups/group-003544-3d0d1f0c2ced_research.md`

## `sources/bpf-next/fs/btrfs/subpage.c`
Purpose: implementation of subpage state tracking when Btrfs sectors or metadata blocks are smaller than the folio size. It adds per-sector bitmaps for folio status and lock state.

- Important symbols:
  `btrfs_attach_folio_state()` / `btrfs_detach_folio_state()` manage `folio->private` attachment for subpage-aware folios.
  `btrfs_alloc_folio_state()` sizes the bitmap array as `btrfs_bitmap_nr_max * sectors-per-folio`.
  `btrfs_folio_inc_eb_refs()` / `btrfs_folio_dec_eb_refs()` protect metadata folio-private lifetime during extent-buffer attach/detach.
  `subpage_calc_start_bit` and `btrfs_subpage_clamp_range()` normalize sector-range operations into bitmap offsets.
  `btrfs_folio_end_lock()`, `btrfs_folio_set_lock()`, and `btrfs_folio_end_lock_bitmap()` bridge ordinary folio locking with subpage-range locking.
  `btrfs_subpage_set_*`, `clear_*`, `test_*` implement per-range status for `uptodate`, `dirty`, `writeback`, `ordered`, `checked`.
  `IMPLEMENT_BTRFS_PAGE_OPS` generates generic data-folio and metadata-extent-buffer wrappers that fall back to normal folio flags when subpage mode is inactive.
  `btrfs_subpage_clear_and_test_dirty()` and `btrfs_meta_folio_clear_and_test_dirty()` are important writeback helpers.
- Dependencies visible here:
  folio/page APIs, atomic and bitmap primitives, `btrfs_inode.h` inode typing, logging helpers from `messages.h`, and subpage policy from `subpage.h`.
- Integration role:
  this code lets Btrfs keep sector-granular state on a larger folio, especially for metadata-on-subpage systems where page lock granularity is too coarse.
- Risks:
  mixed use of folio lock plus bitmap/atomic state is subtle; the code explicitly handles pages locked via plain `lock_page()` with zero subpage lock bits.
  Metadata support is intentionally constrained: no large folios for metadata, metadata cannot cross 64K page boundaries, and some flags (`ordered`, `checked`, `locked`) are transitional/deprecated per comments.
  Writeback correctness depends on not clearing TOWRITE too early when a folio remains dirty.
- Study notes:
  the overview comment explains why Btrfs stops relying on page lock granularity for metadata.
  Focus on the bitmap layout and the wrapper macros; much of the file is generated patterns over the same per-sector state model.
