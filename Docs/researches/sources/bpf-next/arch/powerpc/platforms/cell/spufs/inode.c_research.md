# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/inode.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/inode.c`
- Purpose: filesystem implementation for mounting `spufs`, creating context/gang directories, populating pseudo-files, and module init/exit.
- Important symbols: inode cache `spufs_inode_cache`; superblock context structs; `spufs_create()` syscall backend; `spufs_mkdir()`/`spufs_fill_dir()`; gang/context open helpers; affinity setup helpers `spufs_assert_affinity()` / `spufs_set_affinity()`; fs init path `spufs_init()`.
- Dependencies/config: depends on `spu_management_ops` existence, scheduler init, syscall registration, OF property `/spu-isolation` loader extraction, and file descriptor plumbing for returned context/gang directory fds.
- Integration role: front door from syscall/API layer into actual `spufs` objects. It converts `spu_create` requests into directories populated from `file.c` descriptor tables.
- Risks: context lifetime is tied to directory lifetime and close path removal (`spufs_dir_close`); affinity validation is nontrivial and reads global node/SPU state; isolated mode depends on firmware-provided loader blob; some code uses raw `alive` counters for gang liveness.
- Study notes: the most useful path is `spufs_create()` -> `spufs_create_context()`/`spufs_create_gang()` -> `spufs_mkdir()` -> `spufs_fill_dir()`.
