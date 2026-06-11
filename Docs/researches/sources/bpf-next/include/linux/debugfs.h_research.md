# Research: sources/bpf-next/include/linux/debugfs.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/debugfs.h`
- Purpose: full public API for debugfs object creation and simple attribute/file helpers.
- Important symbols/config: typed creators (`debugfs_create_u{8,16,32,64}`, bool, string, blob, regset32, arrays), file creation APIs including `_Generic`-selected `debugfs_create_file`, attribute helper macros `DEFINE_DEBUGFS_ATTRIBUTE*`, cancellation support, and `debugfs_initialized()`.
- Dependencies/integration: relies on VFS, seq_file, file_operations, and optional runtime PM in regset dumping. All real functionality is gated by `CONFIG_DEBUG_FS`; disabled builds return `ERR_PTR(-ENODEV)` or no-op stubs rather than `NULL`.
- Risks/study notes: API intentionally encourages callers to ignore creation failures, but that only works if later removal helpers are used consistently with error dentries. The `_Generic` `debugfs_create_file` overload is convenient but type-sensitive: wrong fops pointer type changes which wrapper gets called. Cancellation hooks indicate debugfs file ops may run concurrently with teardown and need explicit coordination.
