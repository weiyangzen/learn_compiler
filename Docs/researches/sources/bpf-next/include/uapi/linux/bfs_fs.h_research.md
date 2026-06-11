# Research: sources/bpf-next/include/uapi/linux/bfs_fs.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/bfs_fs.h`
Purpose: On-disk format definitions and helper macros for the BFS filesystem.

Important symbols/configuration: Block constants `BFS_BSIZE_BITS`, `BFS_BSIZE`, `BFS_MAGIC`, inode/layout structs `bfs_inode`, `bfs_dirent`, `bfs_super_block`, directory sizing constants, vnode type values `BFS_VDIR`/`BFS_VREG`, and conversion helpers/macros such as `BFS_OFF2INO`, `BFS_INO2OFF`, `BFS_FILESIZE`, `BFS_FILEBLOCKS`, `BFS_UNCLEAN`.

Dependencies/integration: Includes `<linux/types.h>` but macros call `le32_to_cpu(...)` and reference `SB_RDONLY`, so effective use depends on additional kernel headers/context. This is a disk-format ABI between filesystem code and BFS images.

Risks: Little-endian fields are explicit in the structs, but some macros compare raw fields without conversion, e.g. `BFS_FILESIZE(ip)` checks `i_sblock == 0` directly. `BFS_UNCLEAN` assumes access to a superblock object with `s_flags`. Macro-heavy API can hide type/side-effect pitfalls.

Study notes: Distinguish raw on-disk fields from CPU-endian values. The helper macros are as important as the structs because they encode inode/block arithmetic and “unclean” state detection.
