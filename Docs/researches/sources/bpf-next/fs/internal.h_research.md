# Research: sources/bpf-next/fs/internal.h

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/internal.h`
- Purpose: private FS subsystem header exposing internal VFS entry points across `fs/` implementation files.
- Important symbols: prototypes for mount helpers (`path_mount`, `path_umount`, `path_pivot_root`), filename-based operations (`filename_*`), write-access helpers (`mnt_get_write_access_file`, `file_put_write_access`), superblock remount helpers (`reconfigure_super`, `sb_start_ro_state_change`, `sb_end_ro_state_change`), open/truncate/chown/chmod internals, xattr/ACL helpers, and miscellaneous dcache/nsfs/stat/splice helpers.
- Configuration: many declarations are feature-gated, e.g. `CONFIG_BLOCK` for `bdev_cache_init`, `CONFIG_FS_POSIX_ACL` for ACL helpers.
- Dependencies: ties together multiple internal source files (`namei.c`, `namespace.c`, `inode.c`, `xattr.c`, etc.) without exposing these interfaces as public headers.
- Integration role: this is the internal contract layer for `fs/`; files in this work item include it to reach non-exported VFS helpers.
- Risks: since these are private interfaces, callsites are tightly coupled to VFS internals and memory-ordering rules, especially around readonly-remount helpers.
- Study notes: use it as a map of internal cross-file dependencies, not for behavior; the inline helpers around readonly state changes and file write access are the most behaviorally interesting parts.
