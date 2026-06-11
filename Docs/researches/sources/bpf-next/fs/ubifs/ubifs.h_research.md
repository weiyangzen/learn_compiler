# Research: sources/bpf-next/fs/ubifs/ubifs.h

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/ubifs/ubifs.h`
- Central internal UBIFS header: pulls in kernel dependencies, exposes all cross-module prototypes, and defines the in-memory state for inode, journal, TNC, LPT, budgeting, GC, replay, authentication, and mount options.
- Key symbols are `struct ubifs_info` as the per-superblock state hub, `struct ubifs_inode` as the in-memory inode wrapper, and the TNC/LPT types (`ubifs_znode`, `ubifs_zbranch`, `ubifs_lprops`, `ubifs_cnode` family).
- Configuration gates materially change behavior: `CONFIG_FS_ENCRYPTION`, `CONFIG_UBIFS_FS_AUTHENTICATION`, `CONFIG_UBIFS_FS_XATTR`, and `CONFIG_UBIFS_FS_SECURITY` toggle fields, helper behavior, and exported ops.
- Integration role: every UBIFS `.c` file depends on this header for shared locking rules, state ownership, helper wrappers, and subsystem entry points.
- Main risk is concurrency complexity. The comments document many lock and ordering requirements (`ui_mutex`, `xattr_sem`, `tnc_mutex`, `lp_mutex`, `commit_sem`, `buds_lock`, `log_mutex`); violating them would break consistency rather than type-checking.
- Study notes: the authentication helpers are intentionally no-ops when auth is disabled, so call sites should use the wrappers, not raw crypto APIs. The long comment on `struct ubifs_info` is effectively the subsystem map.
