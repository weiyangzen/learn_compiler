# Research: sources/bpf-next/fs/jffs2/nodelist.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/nodelist.c`
- Purpose: core in-memory node/dirent/fragtree/inocache manipulation and raw-node-ref accounting.
- Important symbols/config: `jffs2_add_fd_to_list()`, `jffs2_truncate_fragtree()`, `jffs2_add_full_dnode_to_inode()`, `jffs2_lookup_node_frag()`, inocache add/get/delete/free helpers, raw-node-ref linking/freeing, `jffs2_scan_dirty_space()`, and `__jffs2_ref_totlen()`.
- Dependencies: rbtree helpers, block accounting from `jffs2_sb_info`, debug/paranoia macros, and memory allocators from `malloc.c`.
- Integration role: foundational shared logic used by mount scan, readinode build, writes, truncation, GC, and erase.
- Risks: fragtree update logic is subtle around overlaps, splits, holes, and `REF_PRISTINE` downgrades; duplicate-dirent resolution obsoletes one side based on version; raw-node-ref accounting bugs would corrupt global size counters.
- Study notes: the code distinguishes “full dnodes” from “node fragments”; fragments represent logical byte ranges, while multiple frags may point at one physical node.
