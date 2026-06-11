# Research: sources/bpf-next/fs/remap_range.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/remap_range.c`
- **Purpose:** Generic VFS helpers for file range remap/clone/dedupe validation and execution.
- **Important symbols/config:** `generic_remap_checks`, `remap_verify_area`, `__generic_remap_file_range_prep`, `generic_remap_file_range_prep`, `vfs_clone_file_range`, `vfs_dedupe_file_range_one`, `vfs_dedupe_file_range`, plus internal pagecache comparison helpers for dedupe.
- **Dependencies:** Uses file/inode mode checks, write limits, fs block alignment, DAX compare hooks, folio/pagecache reads, fsnotify, and filesystem `remap_file_range` / `copy_file_range` ops.
- **Integration role:** Sits beneath syscall and filesystem-specific remap implementations, enforcing common policy and fallback behavior.
- **Risks:** Alignment and EOF rules are subtle, especially partial EOF block handling and `REMAP_FILE_CAN_SHORTEN`. Dedupe requires byte-for-byte comparison and permission checks on destination files. Same-file overlap is rejected.
- **Study notes:** Read `generic_remap_checks` and `generic_remap_check_len` first; they encode most of the externally visible validation policy.
