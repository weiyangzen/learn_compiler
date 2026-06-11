# Research: sources/bpf-next/fs/ufs/super.c

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/ufs/super.c`
Purpose: UFS superblock lifecycle, mount/remount parsing, on-disk superblock/cylinder-group loading, sync, exportfs hooks, and module registration.

Important symbols/configuration:
- Mount parameters:
  - `ufstype=` parsed via `ufs_param_ufstype`.
  - `onerror=` parsed via `ufs_param_onerror`.
- `ufs_fill_super()` is the core mount path:
  - initializes `ufs_sb_info` / `ufs_sb_private_info`
  - selects format defaults by `s_flavour`
  - reads superblock with retry logic for changed fragment/superblock sizes and NeXTstep offsets
  - detects endianness by probing `fs_magic`
  - validates block/fragment sizes and clean-state bits
  - populates cached geometry/format fields in `uspi`
  - loads root inode and optional cylinder-group state.
- `ufs_setup_cstotal()` / `ufs_put_cstotal()` normalize stats placement differences between UFS variants.
- `ufs_read_cylinder_structures()` and `ufs_put_super_internal()` manage in-memory cylinder-group summaries.
- `ufs_mark_sb_dirty()` queues delayed superblock sync work; `ufs_sync_fs()` writes time/state/stat totals.
- Export support uses `ufs_nfs_get_inode()`, `ufs_fh_to_dentry()`, `ufs_fh_to_parent()`, `ufs_get_parent()`.

Dependencies:
- Linux mount API (`fs_context`, `fs_parser`), VFS/superblock APIs, buffer cache, workqueues, exportfs.
- UFS-specific disk-layout accessors from `ufs_fs.h`, endian helpers from `swab.h`, state accessors from `util.h`.

Integration role:
- This is the main bridge from block device + mount options to a live UFS instance.
- It sets `s_op`, `s_export_op`, max file size, timestamp ranges, and module registration via `ufs_fs_type`.

Risks:
- Variant handling is dense: `s_flavour`, `s_flags`, endian selection, and differing stat/state field locations all interact.
- Error paths in `ufs_fill_super()` are long and format-specific; cleanup correctness matters.
- Several ufstypes are forcibly read-only; a wrong `ufstype=` can still reach parsing and potentially misinterpret disk data before rejection/warnings.
- Delayed sync means superblock updates are not written immediately after every mutation.

Study notes:
- The key mental model is “probe format defaults, read raw superblock, then overwrite cached geometry with on-disk values.”
- `ufs_max_bytes()` shows how UFS1/UFS2 pointer fanout is turned into VFS `s_maxbytes`.
- `CONFIG_UFS_DEBUG` adds rich structure dumps; useful when correlating disk layout with parsed fields.
