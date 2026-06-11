# Research: sources/bpf-next/fs/lockd/svcsubs.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/svcsubs.c`
- Purpose: support layer for lockd server file/lock/share resource management. It owns the global NLM file hash, opens/closes backing files through `nlmsvc_ops`, and traverses files to reclaim resources by host, superblock, or IP.
- Important symbols/config: `nlm_lookup_file()` hashes `struct nfs_fh` into `nlm_files[]`, opens read/write backing files lazily via `nlm_do_fopen()`, and refcounts `struct nlm_file::f_count`; `nlm_release_file()` reclaims unused file records. Resource cleanup flows through `nlm_traverse_files()`, `nlmsvc_free_host_resources()`, `nlmsvc_invalidate_all()`, `nlmsvc_unlock_all_by_sb()`, and `nlmsvc_unlock_all_by_ip()`.
- Dependencies/integration: depends on exported lockd binding ops (`nlmsvc_ops->fopen/fclose`), VFS lock lists via `locks_inode_context()` and `for_each_file_lock`, plus share/block cleanup helpers from `svcshare.c` and `svclock.c`. This is the bridge between NFS file handles and actual kernel `struct file` objects used by locking code.
- Risks: global `nlm_file_mutex` is central and can serialize many paths; `nlm_traverse_locks()` must drop/reacquire spinlocks and restart after unlocking, which is correct but fragile; file lifetime is not pure refcounting because VFS lock splitting is invisible, so cleanup relies on full scans and invariants.
- Study notes: `nlm_file_inuse()` is the core leak-prevention check; it considers NLM refs, blocked locks, shares, and any VFS lock whose `fl_lmops` is `&nlmsvc_lock_operations`. The helper match functions show the main reclamation strategies: same host, all clients, same superblock, same server IP.
