# Research: sources/bpf-next/fs/jffs2/scan.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/scan.c`
- Purpose: mount-time media scan that classifies eraseblocks, discovers raw node refs, seeds inode caches/dirent lists, and optionally consumes per-block summaries.
- Important symbols: `jffs2_scan_medium()`, `jffs2_scan_eraseblock()`, `jffs2_scan_classify_jeb()`, `jffs2_scan_inode_node()`, `jffs2_scan_dirent_node()`, `jffs2_scan_make_ino_cache()`, `jffs2_rotate_lists()`.
- Key configuration: `CONFIG_JFFS2_FS_WRITEBUFFER` adds OOB cleanmarker handling; `CONFIG_JFFS2_SUMMARY` adds summary fast-path before full scanning; `CONFIG_JFFS2_FS_XATTR` adds xattr/xref scan handlers.
- Dependencies: MTD point/read APIs, summary subsystem, list/accounting helpers, node-ref allocation/linking, inode-cache creation, and dirty-space accounting.
- Integration role: establishes the initial persistent-state model used by allocation, GC, read-inode reconstruction, and background thread wake logic.
- Risks: scan logic mixes raw flash parsing with live accounting updates; malformed headers mostly degrade into dirty-space marking rather than hard failure, so accounting correctness is critical; summary fallback must fully reset `jeb` state before a full scan.
- Study notes: pay attention to block end states (`BLK_STATE_*`), the distinction between `used`, `unchecked`, `dirty`, `wasted`, `free`, and how `nextblock` is chosen from partially dirty blocks with the most free space.
