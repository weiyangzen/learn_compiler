# Research: sources/bpf-next/fs/jffs2/jffs2_fs_sb.h

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/jffs2_fs_sb.h`
- Purpose: superblock-private JFFS2 state definition.
- Important symbols/config: `struct jffs2_sb_info` fields for MTD binding, global size accounting, GC thread state, block lists, inocache hash/waitqueue/lock, erase coordination, write-buffer support, summary state, mount options, and optional xattr subsystem state.
- Dependencies: MTD layer, workqueues/completions/mutexes/spinlocks/RW semaphores, and optional xattr support.
- Integration role: single control plane object shared across mount, allocation, GC, erase, xattr, and write-buffer code.
- Risks: many counters and list heads must remain perfectly synchronized; several semaphore/lock domains coexist (`alloc_sem`, `erase_completion_lock`, `inocache_lock`, `erase_free_sem`, `wbuf_sem`, optional `xattr_sem`).
- Study notes: reserved-block thresholds (`resv_blocks_*`) are policy knobs used throughout allocation/GC scheduling.
