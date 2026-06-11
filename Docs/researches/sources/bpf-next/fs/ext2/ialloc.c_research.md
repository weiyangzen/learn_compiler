# Research: sources/bpf-next/fs/ext2/ialloc.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/ialloc.c`
- Implements inode bitmap reading, inode allocation/freeing, inode-group selection policies, directory spreading, and free-inode/dir counters.
- Important symbols: `ext2_new_inode()`, `ext2_free_inode()`, `find_group_dir()`, `find_group_orlov()`, `find_group_other()`, `ext2_preread_inode()`, `ext2_count_free_inodes()`, `ext2_count_dirs()`.
- Dependencies/integration: uses quota initialization/allocation, ACL/security initialization, group descriptor counters, Orlov allocator debt tracking in `s_debts`, and later hands inodes to `inode.c`/`namei.c`.
- Risks/study notes: allocation policy differs sharply for directories vs non-directories; bitmap races are handled by retry-in-group loops; cleanup paths are subtle because quota, inode insertion, ACL, and security setup can fail after the bitmap bit is claimed.
