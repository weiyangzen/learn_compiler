# Research: sources/bpf-next/fs/f2fs/inline.c

Source group: `group-003579-0c47a0521be8`
Grouped report: `Docs/researches/groups/group-003579-0c47a0521be8_research.md`

## `sources/bpf-next/fs/f2fs/inline.c`
- Purpose: inline-data and inline-dentry support, including read/write paths, conversion to regular blocks, recovery, lookup, insertion/deletion, readdir, and fiemap reporting.
- Important symbols: `f2fs_may_inline_data()` / `f2fs_may_inline_dentry()` gate feature use; `f2fs_read_inline_data()` and `f2fs_write_inline_data()` handle inline file contents; `f2fs_convert_inline_inode()` / `f2fs_convert_inline_folio()` migrate inline file data to a real block; `f2fs_try_convert_inline_dir()` and `do_convert_inline_dir()` migrate inline directories; `f2fs_inline_data_fiemap()` exposes inline extents to fiemap.
- Configuration and dependencies: tied to inode inline flags, xattr layout, encryption/verity/compression exclusions, dentry helpers, node/block allocation, and recovery/truncate helpers. Flexible inline xattr support changes space accounting.
- Integration role: optimizes small files and small directories by storing payload inside the inode node page, while still providing conversion paths when data grows or directory topology requires regular blocks/hash layout.
- Risks: inline-to-block conversion is subtle because data must remain crash-recoverable while flags and storage layout change. The code contains explicit corruption checks for impossible states like inline data plus allocated data blocks. Directory conversion also has a recovery path that reconstructs inline contents on failure.
- Study notes: separate “inline file data” from “inline dentry” mentally; they share inode storage but have different conversion logic. The transition helpers are the most important routines here.
