# Research: sources/bpf-next/fs/zonefs/file.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/zonefs/file.c`
- Purpose: file I/O path for zonefs, including iomap mapping, buffered/direct IO, truncate-as-zone-management, mmap rules, fsync, splice, and explicit-open accounting.
- Important symbols: iomap ops (`zonefs_read_iomap_begin`, `zonefs_write_iomap_begin`), AOPS `zonefs_file_aops`, write paths `zonefs_file_dio_write` / `zonefs_file_buffered_write`, read path `zonefs_file_read_iter`, truncate `zonefs_file_truncate`, open/close accounting `zonefs_seq_file_write_open` / `_close`, file ops table `zonefs_file_operations`.
- Dependencies/config: depends on iomap, zone state from `zonefs.h`, block-zone management ops, writeback, direct-IO completion callbacks, and explicit-open mount option behavior.
- Integration role: enforces zonefs semantics at VFS boundary: sequential-zone files require append-style aligned direct writes; conventional-zone files allow normal buffered/mmap writeback; truncate maps to zone reset/finish.
- Risks: sequential write ordering assumptions explicitly rely on block-layer zoned scheduling; `z_wpoffset` is advanced before IO completion and corrected only on error recovery; explicit-open close failures can force read-only remount to avoid exhausting device zone resources.
- Study notes: key split is conventional vs sequential zone handling. `zonefs_write_checks` and `zonefs_file_dio_write` are the main policy checkpoints.
