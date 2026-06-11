# Research: sources/bpf-next/fs/mpage.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/mpage.c`
- Purpose: generic block-filesystem multipage read/write helpers that aggregate contiguous folios into BIOs and fall back to buffer-head paths when mapping is irregular.
- Important symbols:
  - Read path: `mpage_readahead()`, `mpage_read_folio()`, `do_mpage_readpage()`, `mpage_read_end_io()`.
  - Write path: `__mpage_writepages()`, `mpage_write_folio()`, `mpage_write_end_io()`, `clean_buffers()`.
  - BIO submission helpers: `mpage_bio_submit_read()` / `mpage_bio_submit_write()`.
- Dependencies/integration:
  - Filesystems supply `get_block_t`; Minix connects through `minix_writepages()` and `minix_read_folio()` in `inode.c`.
  - Uses folio APIs, BIO APIs, buffer-head state, writeback control, and block helpers like `block_read_full_folio()` / `block_write_full_folio()`.
- Behavior/risk points:
  - The “fast” path requires contiguous mappings, no mid-folio hole-to-data transitions, and no preexisting awkward buffer state; otherwise it falls back to buffer-head-based helpers (`confused:` path).
  - Read BIOs never intentionally contain partial folios except EOF handling.
  - Writeback zeroes the tail beyond `i_size` on partial-EOF folios before submission.
- Study notes:
  - `BH_Boundary` is used to force earlier BIO submission so indirect-block reads happen in better order.
  - Cached `map_bh` state is reused across adjacent folios to reduce repeated `get_block()` calls.
