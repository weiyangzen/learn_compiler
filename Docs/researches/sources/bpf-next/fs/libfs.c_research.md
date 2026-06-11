# Research: sources/bpf-next/fs/libfs.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/libfs.c`
- Purpose: generic VFS helper library for simple/pseudo/in-memory filesystems, providing common inode, directory, buffer, transaction, offset-map, fsync, and dentry utilities.
- Important symbols: `simple_getattr/statfs/lookup/open/link/unlink/rmdir/rename/setattr`; dcache-backed directory ops (`dcache_dir_*`, `simple_dir_operations`); offset-based directory iteration (`simple_offset_*`, `simple_offset_dir_operations`); pagecache helpers (`ram_aops`, `simple_write_begin/end`); pseudo-fs scaffolding (`init_pseudo()`); transaction helpers (`simple_transaction_*`); simple attribute helpers (`simple_attr_*`); export helpers (`generic_encode_ino32_fh`, `generic_fh_to_*`); stashed-dentry helpers; empty-dir helpers; casefold helpers under `CONFIG_UNICODE`.
- Dependencies/configuration: wide VFS dependency surface; optional behavior compiled under `CONFIG_UNICODE` and `CONFIG_FS_ENCRYPTION`; many functions are exported for reuse across unrelated filesystems.
- Integration role: kernfs directly consumes several helpers from here, notably `simple_statfs`, `ram_aops`, `noop_fsync`, `kfree_link`, and empty-dir support; lockd `procfs.c` uses `simple_transaction_*` and `simple_read_from_buffer`.
- Risks: several helpers intentionally omit full filesystem semantics (`simple_setattr` ignores on-disk size handling, `noop_fsync` is a stub, direct-write fallback has nuanced error accounting); offset-map helpers require caller serialization; recursive removal mutates dentries/inodes aggressively.
- Study notes: treat this as infrastructure, not one subsystem; for kernfs/lockd research, focus on helpers actually referenced by the provided files.
