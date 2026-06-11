# Research: sources/bpf-next/fs/hfsplus/super.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/super.c`
- Filesystem lifecycle core: inode allocation/free, `iget`, mount/fill-super, remount policy, sync/commit, delayed writeback scheduling, unmount teardown, and module registration.
- Important symbols: `hfsplus_iget()`, `hfsplus_fill_super()`, `hfsplus_sync_fs()`, `hfsplus_commit_superblock()`, `hfsplus_mark_mdb_dirty()`, `hfsplus_prepare_volume_header_for_commit()`, `hfsplus_fs_type`, `hfsplus_context_ops`.
- Dependencies/integration: orchestrates everything else: options parsing, raw volume-header reads, B-tree open/close, allocation/root/hidden-dir inode loading, xattr handlers, NLS setup, metadata writeout, and delayed work/RCU cleanup.
- Risks/study notes: mount policy forces read-only on unclean, soft-locked, or journaled volumes unless `force`; hidden-directory creation mutates catalog/security state during mount; `hfsplus_system_write_inode()` writes volume-header forks and optionally B-trees under nested lock classes; delayed sync relies on queued work and later explicit barrier flushes for persistence guarantees.
