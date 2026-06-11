# Research: sources/bpf-next/fs/debugfs/file.c

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/debugfs/file.c`
- Purpose: debugfs file-access layer: removal-safe open/read/write/ioctl/poll proxies, cancellation handling, lockdown enforcement, and convenience creators for typed scalar/string/blob/register files.
- Important symbols/configuration: `debugfs_fsdata` is lazily installed in `dentry->d_fsdata` by `__debugfs_file_get()`; proxy fops `debugfs_open_proxy_file_operations`, `debugfs_full_proxy_file_operations`, `debugfs_full_short_proxy_file_operations`; macros `FULL_PROXY_FUNC`/`SHORT_PROXY_FUNC`; lockdown filter `debugfs_locked_down()`.
- Dependencies: relies on `DEBUGFS_I(inode)` from `internal.h`, dcache removal state (`d_unlinked`), refcount/completion/mutex primitives, `simple_attr_*`, seq_file, PM runtime, I/O memory helpers, security lockdown hooks.
- Integration role: all regular debugfs file creation paths in `inode.c` route here through proxy fops so module/file operations remain safe while dentries are being removed. Also exposes many exported helper constructors (`debugfs_create_u32`, `debugfs_create_bool`, `debugfs_create_regset32`, etc.).
- Risks: file implementations passed to `_unsafe` creators must call `debugfs_file_get()`/`put()` correctly; cancellation API requires balanced `debugfs_enter_cancellation()`/`leave_cancellation()`; string writes use RCU replacement and `synchronize_rcu()`, so callers must treat stored pointers as dynamically replaced; lockdown behavior depends on mode bits and operation surface.
- Study notes: read `__debugfs_file_get()` together with removal path in `inode.c`; understand difference between “open proxy only” vs “full proxy” protection; typed creators are thin wrappers over `DEFINE_DEBUGFS_ATTRIBUTE` or small bespoke fops.
