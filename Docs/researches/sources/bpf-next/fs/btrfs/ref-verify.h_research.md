# Research: sources/bpf-next/fs/btrfs/ref-verify.h

Source group: `group-003540-c63478bc0efb`
Grouped report: `Docs/researches/groups/group-003540-c63478bc0efb_research.md`

## `sources/bpf-next/fs/btrfs/ref-verify.h`
- Purpose: small debug-gated interface for reference verification.
- Important symbols/configuration: under `CONFIG_BTRFS_DEBUG`, exports `btrfs_build_ref_tree()`, `btrfs_ref_tree_mod()`, `btrfs_free_ref_cache()`, `btrfs_free_ref_tree_range()`, and `btrfs_init_ref_verify()`. Without debug, all become no-op inline stubs.
- Dependencies: `struct btrfs_fs_info`, `struct btrfs_ref`, Linux rbtree types, and `spin_lock_init()` when debug is enabled.
- Integration role: lets the rest of Btrfs call into ref verification unconditionally while compiling it out cheaply for non-debug builds.
- Risks/study notes: behavior differences are compile-time, not runtime. Any code relying on side effects from verification must tolerate the stubbed-out path completely.
