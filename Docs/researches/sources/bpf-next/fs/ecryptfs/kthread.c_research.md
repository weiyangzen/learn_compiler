# Research: sources/bpf-next/fs/ecryptfs/kthread.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/kthread.c`
- Purpose: dedicated kernel thread that retries lower-file opens with elevated/opening-context behavior when direct open fails for writable access.
- Important symbols/configuration: request struct `ecryptfs_open_req`, global controller `ecryptfs_kthread_ctl`, worker loop `ecryptfs_threadfn()`, lifecycle `ecryptfs_init_kthread()` / `ecryptfs_destroy_kthread()`, and public API `ecryptfs_privileged_open()`.
- Dependencies: kernel thread, freezer, waitqueue, completion, and lower `dentry_open()` semantics.
- Integration role: used by `main.c` lower-file initialization; it provides the fallback path that lets eCryptfs maintain a shared lower file with RW access when a normal open using current creds is insufficient.
- Risks: shutdown races are handled manually with a zombie flag and request completion; this is infrastructure-heavy for a single fallback behavior, so ordering with module teardown matters.
- Study notes: direct `dentry_open()` is attempted first in `ecryptfs_privileged_open()`. The thread path is only used when RW open fails and the lower inode is not read-only.
