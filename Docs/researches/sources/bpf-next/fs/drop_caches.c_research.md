# Research: sources/bpf-next/fs/drop_caches.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/drop_caches.c`
- Purpose: implements `/proc/sys/vm/drop_caches`, allowing manual pagecache and slab reclamation.
- Important symbols: `sysctl_drop_caches`, `drop_pagecache_sb()`, `drop_caches_sysctl_handler()`, `drop_caches_table`, `init_vm_drop_caches_sysctls()`.
- Dependencies: VFS inode/superblock traversal, MM reclaim helpers (`invalidate_mapping_pages`, `drop_slab`, `lru_add_drain_all`), sysctl registration.
- Integration role: sysctl write handler drives whole-system cache dropping and emits VM event counters.
- Risks: intentionally global and disruptive; iterates all superblocks/inodes with careful refcounting and rescheduling to avoid softlockups; mode bits allow suppressing repeated logs via bit 4.
- Study notes: accepted values are constrained by `extra1 = SYSCTL_ONE` and `extra2 = SYSCTL_FOUR`, so valid writes are 1..4 with bitwise semantics inside the handler.
