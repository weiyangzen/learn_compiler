# Research: sources/bpf-next/fs/ocfs2/mmap.c

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/mmap.c`
- Purpose: clustered mmap fault and `page_mkwrite` support, ensuring writable faults cooperate with OCFS2 cluster locking and allocation rules.
- Important symbols/config: `ocfs2_fault()` wraps `filemap_fault()` with signal blocking; `ocfs2_page_mkwrite()` takes inode cluster lock plus `ip_alloc_sem` and delegates to `__ocfs2_page_mkwrite()`, which uses `ocfs2_write_begin_nolock()` / `ocfs2_write_end_nolock()` to allocate the full page (or tail page) before writeback; `ocfs2_mmap_prepare()` installs `ocfs2_file_vm_ops`.
- Dependencies/integration: depends on mmap/writeback helpers, inode/data locks, and atime-lock acquisition before installing vm ops.
- Risks/study notes: code explicitly handles races where the folio no longer belongs to the mapping due to truncation/downconvert; writable faults serialize against truncate and remote lock conversion, so this path is lock-heavy and signal-sensitive.
