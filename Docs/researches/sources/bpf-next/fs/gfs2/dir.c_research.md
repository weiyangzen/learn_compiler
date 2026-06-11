# Research: sources/bpf-next/fs/gfs2/dir.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/dir.c`
- Purpose: implements GFS2 directory storage and lookup, including stuffed directories, exhash directories, leaf split/doubling, readdir cookie generation, add/delete/rename updates, and exhash leaf deallocation.
- Important symbols/config: `gfs2_dir_{read,search,check,add,del,mvino}`, `gfs2_diradd_alloc_required`, `dir_make_exhash`, `dir_split_leaf`, `dir_double_exhash`, `dir_new_leaf`, `gfs2_dir_hash_inval`, `gfs2_dir_read_leaf`; exhash constants include `GFS2_DIR_MAX_DEPTH`, `GFS2_HASH_INDEX_MASK`, `GFS2_USE_HASH_FLAG`.
- Dependencies/integration: depends on GFS2 block allocation/mapping (`gfs2_alloc_extent`, `gfs2_get_extent`, `gfs2_unstuff_dinode`), metadata I/O, transactions, quota/rgrp management, and directory-entry on-disk formats from `gfs2_ondisk.h`.
- Risks: directory format validation is defensive (`gfs2_check_dirent`, sentinel checks, entry-count cross-checks). Exhash transitions and leaf splits are complex and mutate both leaf blocks and the hash table; cookie generation can switch between pure hash and location-augmented cookies depending on `ar_loccookie`.
- Study notes: the directory file contents mean different things by mode: stuffed linear dirents inside the dinode, or a hash table of leaf block pointers for exhash mode. Read paths gather dirents, optionally sort to stabilize hash collisions, then emit.
