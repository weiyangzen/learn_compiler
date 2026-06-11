# Research: sources/bpf-next/fs/ext4/move_extent.c

Source group: `group-003574-ab1b04de7856`
Grouped report: `Docs/researches/groups/group-003574-ab1b04de7856_research.md`

## `sources/bpf-next/fs/ext4/move_extent.c`
- Purpose: online extent exchange between an origin file and donor file via `ext4_move_extents()`, used for defrag-like block relocation while preserving file contents and journal consistency.
- Key symbols: `struct mext_data` carries both inodes plus current mappings; `ext4_double_down_write_data_sem()` / `ext4_double_up_write_data_sem()` enforce inode-order locking on `i_data_sem`; `mext_move_begin()` revalidates extent state under folio locks and classifies work as `MEXT_SKIP_EXTENT`, `MEXT_MOVE_EXTENT`, or `MEXT_COPY_DATA`.
- Data path: `mext_move_extent()` starts a journal transaction, locks matching folios from both mappings, optionally reads origin data into cache with `mext_folio_mkuptodate()`, swaps extents via `ext4_swap_extents()`, then remaps and dirties origin folio buffers with `mext_folio_mkwrite()`. On post-swap copy failure it tries a reverse swap repair path.
- Dependencies: extent mapping (`ext4_map_blocks`, `ext4_swap_extents`), folio/pagecache APIs, journaling (`ext4_journal_start/stop`, `ext4_jbd2_inode_add_write`), fast-commit exclusion (`ext4_fc_mark_ineligible`), and tracepoints.
- Validation/integration: `mext_check_validity()` rejects unsupported cases like bigalloc, DAX, data journaling, encrypted files, swap/quota files, non-extent inodes, immutable donor, zero-sized files; `mext_check_adjust_range()` enforces page-aligned block offsets and trims to both EOFs.
- Risks/study notes: correctness depends on careful lock ordering and revalidation because `i_data_sem` is not held continuously; `-ESTALE`, `-ENOSPC`, and `-EBUSY` retries reflect races with writeback/journal pressure; the recovery path explicitly warns that failed copy-after-swap can cause data loss if reverse swap also fails.
