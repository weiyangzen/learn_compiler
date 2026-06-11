# Research: sources/bpf-next/include/linux/fs/super.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs/super.h`
Purpose: inline VFS helpers around `struct super_block` write-freeze coordination, blocksize helpers, and encoding queries.
Key symbols/config: `sb_start_write/pagefault/intwrite()`, matching `sb_end_*()`, trylock variants, `sb_write_started()`, `DEFINE_GUARD(super_write, ...)`, `sb_rdonly()`, `sb_is_blkdev_sb()`, `sb_encoding()/sb_same_encoding()` gated by `CONFIG_UNICODE`, plus `freeze_super()` / `thaw_super()` declarations.
Dependencies/integration: builds directly on `super_types.h` freeze levels and `percpu_rw_semaphore`; intended to wrap filesystem mutation paths before inode or mount locks.
Risks/study notes: lock ordering is explicit and critical; misuse of `level - 1` indexing or unpaired start/end calls can break freeze semantics. `sb_same_encoding()` treats pointer equality as fast path but falls back to version/flags match only.
