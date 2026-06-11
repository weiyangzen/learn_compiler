# Research: sources/bpf-next/fs/jffs2/super.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/super.c`
- Purpose: Linux filesystem registration and superblock lifecycle for JFFS2.
- Important symbols: `jffs2_alloc_inode()`, `jffs2_free_inode()`, `jffs2_show_options()`, `jffs2_sync_fs()`, `jffs2_parse_param()`, `jffs2_fill_super()`, `jffs2_put_super()`, `jffs2_kill_sb()`, `init_jffs2_fs()`, `exit_jffs2_fs()`.
- Key configuration: mount options `compr=` and `rp_size=` parsed via `fs_context`; `CONFIG_JFFS2_LZO`, `CONFIG_JFFS2_ZLIB`, `CONFIG_JFFS2_FS_WRITEBUFFER`, and `CONFIG_JFFS2_SUMMARY` affect option display and init banner.
- Dependencies: VFS super/inode/export APIs, MTD superblock helpers, compressor init/exit, slab caches, xattr handlers, and the deeper JFFS2 mount implementation in `jffs2_do_fill_super()`.
- Integration role: top-level entry point connecting kernel mount/remount/unmount flows to the JFFS2 internal state machine and cache allocation.
- Risks: teardown order matters because GC threads, write buffers, summaries, raw-node refs, xattrs, and MTD sync all interact; remount mutates live mount options under `alloc_sem`.
- Study notes: this file is mostly glue, but it shows which subsystems are mandatory at mount/unmount and where Linux-facing behavior diverges from internal JFFS2 mechanics.
