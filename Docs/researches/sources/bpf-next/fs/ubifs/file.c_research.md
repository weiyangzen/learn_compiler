# Research: sources/bpf-next/fs/ubifs/file.c

Source group: `group-003675-d08147bdaa47`
Grouped report: `Docs/researches/groups/group-003675-d08147bdaa47_research.md`

## `sources/bpf-next/fs/ubifs/file.c`
Purpose: regular-file, device-node, symlink, mmap, read/writeback, truncate, setattr, fsync, and address-space operations. This is the core UBIFS file data path.

Important symbols/configuration:
- Read path: `read_block()`, `do_readpage()`, `ubifs_read_folio()`, plus optional sequential `ubifs_bulk_read()`.
- Compression/encryption ordering is explicit: lookup node -> optional `ubifs_decrypt()` -> `ubifs_decompress_folio()`.
- Write budgeting path: `ubifs_write_begin()`, `write_begin_slow()`, `allocate_budget()`, `ubifs_write_end()`, `cancel_budget()`.
- Dirty folio accounting relies on `folio->private` and `PG_checked` semantics described in the header comment.
- Writeback: `ubifs_writepage()` enforces the “don’t persist pages beyond last synced inode size” invariant, calling `write_inode()` before flushing such pages; `do_writepage()` sends data via `ubifs_jnl_write_data()`.
- Attribute/truncation path: `do_truncation()`, `do_setattr()`, `ubifs_setattr()`.
- Mmap write-fault path: `ubifs_vm_page_mkwrite()`.
- Operation tables: `ubifs_file_address_operations`, `ubifs_file_inode_operations`, `ubifs_symlink_inode_operations`, `ubifs_file_operations`.

Dependencies/integration:
- Uses compression/decompression from `compress.c`, crypto from `crypto.c`, and debug checks from `debug.h`.
- Heavily coupled to budgeting, journal write/truncate paths, inode dirtying rules, writeback, folio APIs, fscrypt symlink helpers, and generic VFS file helpers.
- Bulk-read depends on TNC helpers (`ubifs_tnc_get_bu_keys()`, `ubifs_tnc_bulk_read()`) and per-FS scratch `c->bu`.

Risks:
- Budget correctness is distributed across folio flags, dirty state, inode dirty state, and fast/slow path fallbacks; mismatches can leak or under-account reserved space.
- `ubifs_writepage()`’s synced-size logic is central to crash consistency; bypassing it would allow committed pages beyond on-flash inode size.
- Truncation races are subtle; comments explicitly document reliance on page locking and the `ui_size` shadow.
- `ubifs_dirty_folio()` asserts that pages are never dirtied without prior UBIFS budgeting.

Study notes:
- `ui->ui_size` is the internal authoritative size used under `ui_mutex`; `inode->i_size` may transiently move outside that lock during truncate paths.
- Bulk-read is purely an optimization and self-disables when access stops being sequential or layout is unsuitable.
- `ubifs_update_time()` only expects atime updates because UBIFS sets `S_NOCMTIME` and manages mtime/ctime itself.
