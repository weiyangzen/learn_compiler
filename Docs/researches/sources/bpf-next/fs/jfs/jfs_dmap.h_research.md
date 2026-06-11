# Research: sources/bpf-next/fs/jfs/jfs_dmap.h

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/jfs_dmap.h`
- Purpose: declarations, constants, macros, and on-disk/in-memory types for the JFS block allocation map. Important symbols include layout constants (`TREESIZE`, `BPERDMAP`, `LPERCTL`, `MAXAG`), address-conversion macros (`BLKTODMAP`, `BLKTOL0/L1`, `BLKTOAG`), tree math helpers (`TREEMAX`, `BUDSIZE`, `BLKTOCTLLEAF`), and the struct definitions for `dmaptree`, `dmap`, `dmapctl`, `dbmap_disk`, and `bmap`.
- Dependencies/integration/risk: this header encodes the allocator’s geometry and on-disk ABI, and many `.c` algorithms assume these constants are exact. Study note: most of the complexity in `jfs_dmap.c` is only readable once these translation macros and tree-size relationships are understood first.
