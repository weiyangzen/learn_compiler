# Research: sources/bpf-next/fs/gfs2/util.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/util.c`
- Purpose: shared utility implementation for assertions, consistency/I/O error reporting, spectator journal cleanliness checks, freeze-glcok helpers, and withdraw processing.
- Important symbols/config: global slab/mempool declarations, `check_journal_clean()`, `gfs2_freeze_lock_shared()/unlock()`, withdraw path (`gfs2_withdraw()`, `gfs2_withdraw_func()`, `do_withdraw()`, `gfs2_offline_uevent()`), and assertion/consistency/error backends such as `gfs2_consist_*` and `gfs2_io_error_*`.
- Dependencies/integration/risk/study notes: heavily used by allocator, superblock, and metadata paths; operational risk is high because these helpers transition the FS into withdrawn/readonly state and coordinate userspace withdraw helpers; study alongside `util.h` macros to see which sites BUG, warn, withdraw, or panic.
