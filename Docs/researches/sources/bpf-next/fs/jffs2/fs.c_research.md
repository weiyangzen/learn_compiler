# Research: sources/bpf-next/fs/jffs2/fs.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/fs.c`
- Purpose: superblock/inode core: setattr, statfs, inode eviction/iget/new_inode, remount handling, mount setup/teardown helpers, and flash-type setup dispatch.
- Important symbols/config: `jffs2_do_setattr()`, `jffs2_setattr()`, `jffs2_statfs()`, `jffs2_iget()`, `jffs2_new_inode()`, `jffs2_do_fill_super()`, `jffs2_gc_fetch_inode()/release_inode()`, `jffs2_flash_setup()/cleanup()`.
- Dependencies: VFS inode/superblock APIs, ACL/security helpers, mount-time `fs_context`, MTD device type checks, mount/build helpers (`jffs2_do_mount_fs`, `jffs2_sum_exit`, flash-specific setup functions).
- Integration role: this is the main glue from Linux superblock/inode lifecycle into JFFS2’s on-flash node format and in-core caches.
- Risks: setattr for symlinks rereads and rewrites the entire metadata payload; mount flow has a long failure-unwind chain; `jffs2_gc_fetch_inode()` relies on inocache state transitions and mixed `iget/ilookup` behavior to avoid races with deletion.
- Study notes: `jffs2_do_fill_super()` enforces minimum erase-block count, aligns flash size down to erase size, allocates the inocache hash, mounts the medium, then materializes inode 1 as root.
