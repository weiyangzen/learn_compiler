# Research: sources/bpf-next/fs/jffs2/malloc.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/malloc.c`
- Purpose: object allocation layer for JFFS2 slab caches and wrappers.
- Important symbols/config: slab cache globals, `jffs2_create_slab_caches()`, `jffs2_destroy_slab_caches()`, alloc/free wrappers for full/raw nodes, tmp dnode info, node frags, inode caches, refblocks, and optional xattr objects.
- Dependencies: SLAB allocator, `nodelist.h`, and debug allocation tracing macros.
- Integration role: centralizes allocation policy for common fixed-size JFFS2 objects and initializes refblock sentinels (`REF_EMPTY_NODE`, `REF_LINK_NODE`).
- Risks: cache-creation failure unwinds by destroying possibly partially initialized caches; `jffs2_prealloc_raw_node_refs()` mutates `jeb->allocated_refs` and linked refblock chains and is sensitive to caller ordering.
- Study notes: raw node refs are allocated in blocks sized around 256 bytes, with the last slot reserved as a link/sentinel entry.
