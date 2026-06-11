# Research: sources/bpf-next/fs/squashfs/super.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/super.c`
- Purpose: mount-time initialization, fs-context parameter parsing, statfs/show_options hooks, inode-cache setup, and module registration.
- Important symbols: mount options `errors=` and `threads=`; `squashfs_fill_super()` performs all validation/allocation; `supported_squashfs_filesystem()` checks version and codec support; `squashfs_put_super()` frees runtime state.
- Dependencies: block device mount helpers, all SquashFS table readers, decompressor setup, xattr support, VFS super operations.
- Integration role: orchestration point that wires every other SquashFS component together.
- Risks: long failure path with many partially initialized resources; mount behavior depends on both compile-time and runtime decompressor-thread policy. Sanity checks on `bytes_used`, block size/log, root inode, and table ordering are the primary corruption barrier.
- Study notes: when device block size equals page size, mount creates a synthetic inode solely to back compressed-block page-cache reuse.
