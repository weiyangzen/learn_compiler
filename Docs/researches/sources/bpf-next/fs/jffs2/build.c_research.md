# Research: sources/bpf-next/fs/jffs2/build.c

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jffs2/build.c`
- Purpose: mount-time filesystem construction for JFFS2, including medium scan, inode/link reconstruction, orphan cleanup, xattr subsystem build, eraseblock list allocation, and GC trigger-threshold calculation.
- Important symbols: `jffs2_build_filesystem()` runs the multi-pass build; `jffs2_build_inode_pass1()` increments child link counts from scanned dirents; `jffs2_build_remove_unlinked_inode()` obsoletes unreachable inode nodes and cascades child cleanup; `jffs2_calc_trigger_levels()` derives space thresholds; `jffs2_do_mount_fs()` allocates block state and kicks off summary/build setup.
- Dependencies/configuration: depends on scan/build helpers from other JFFS2 units, xattr subsystem init/clear, summary init/exit, eraseblock and inode-cache structures, and `jffs2_blocks_use_vmalloc()` for large block arrays.
- Integration role: this is the mount-time bridge from raw flash scan results to coherent in-memory JFFS2 state used by normal runtime operations and background GC.
- Risks: multi-pass cleanup is sensitive to link-count bookkeeping and reuses `pino_nlink` for two different meanings during build; directory hardlinks are treated as anomalous and only warned about later; mount memory footprint scales with eraseblock count; error unwinding must free partially built scan dirents and xattr state.
- Study notes: read the comment above `jffs2_build_filesystem()` first, then map each pass to the actual loops; `jffs2_calc_trigger_levels()` is the policy summary for when writes/deletes/GC are allowed.
