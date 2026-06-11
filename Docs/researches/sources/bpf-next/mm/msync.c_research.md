# Research: sources/bpf-next/mm/msync.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/msync.c`
- Purpose: `msync()` syscall implementation over mapped file-backed ranges.
- Important symbols/config: single syscall body `SYSCALL_DEFINE3(msync)`; flag handling for `MS_ASYNC`, `MS_INVALIDATE`, `MS_SYNC`.
- Key dependencies: `find_vma()`, `mmap_read_lock`, `vfs_fsync_range()`, VMA/file offset calculation via `vm_pgoff`.
- Integration role: walks VMAs spanning the requested range, ignores holes but returns `-ENOMEM` afterward, and for `MS_SYNC` on shared file mappings temporarily drops `mmap_lock` to fsync the file range.
- Risks: the lock drop/reacquire around `vfs_fsync_range()` means the VMA set can change between iterations; the code compensates by restarting lookup at `start`. `MS_INVALIDATE` rejects locked VMAs with `-EBUSY`.
- Study notes: behavior is intentionally conservative and much simpler than older `msync` expectations; `MS_ASYNC` is effectively a no-op aside from validation/hole handling.
