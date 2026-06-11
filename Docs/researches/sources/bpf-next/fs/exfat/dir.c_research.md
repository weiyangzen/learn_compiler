# Research: sources/bpf-next/fs/exfat/dir.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/dir.c`
- Purpose: directory entry parsing, cached entry-set access, readdir iteration, entry initialization/removal, and volume-label read/write.
- Important symbols: `exfat_get_entry_type()` decodes raw dentry tags into internal `TYPE_*`; `exfat_get_dentry()` maps a directory entry index to sector/offset; `exfat_get_dentry_set()`/`exfat_put_dentry_set()` expose multi-entry file records as cached buffer-head arrays; `exfat_find_dir_entry()` performs on-disk name lookup with hint tracking; `exfat_iterate()` is the directory `iterate_shared` path.
- Dependencies: uses chain walking/allocation from `fatent.c`, name conversion from `nls.c`, shared structs/macros from both headers, and `s_lock` for serialized directory mutation/scan.
- Integration role: this is the exFAT record-layer core. `namei.c`, `inode.c`, and volume-label ioctls all depend on these entry-set helpers and on-disk record constructors.
- Risks/study notes: file records are multi-entry sequences with strict FILE/STREAM/NAME ordering, and validation logic enforces that. Empty-slot scanning is permissive about deleted-after-unused patterns for compatibility. `exfat_iterate()` intentionally drops `s_lock` before `dir_emit*()` because page faults may occur.
