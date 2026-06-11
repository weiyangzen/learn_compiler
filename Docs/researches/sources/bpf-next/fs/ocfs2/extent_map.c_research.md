# Research: sources/bpf-next/fs/ocfs2/extent_map.c

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/extent_map.c`
- Purpose: in-memory extent cache plus extent/hole lookup helpers for block mapping, fiemap, seek-hole/data, overwrite detection, and virtual block reads.
- Important symbols/configuration: the cache is intentionally tiny and LRU-like via `ocfs2_extent_map` / `ocfs2_extent_map_item`; `ocfs2_extent_map_insert_rec()` merges or overwrites entries; `ocfs2_get_clusters_nocache()` is the authoritative on-disk extent lookup; `ocfs2_fiemap()`, `ocfs2_overwrite_io()`, and `ocfs2_seek_data_hole_offset()` are major consumers.
- Dependencies: uses OCFS2 dinode/extent-tree readers (`ocfs2_find_leaf`, `ocfs2_read_extent_block`, `ocfs2_search_extent_list`), inode/block conversion helpers, inode lock + `ip_alloc_sem` conventions from `dlmglue.c`, and generic VFS/fiemap code.
- Integration role: this file is the mapping layer between logical file offsets/clusters and physical storage. `file.c` depends on it for writes, zeroing, fallocate/punch-hole, reflink/refcount checks, and read path block lookup.
- Risks and study notes: the cache only stores three entries (`OCFS2_MAX_EXTENT_MAP_ITEMS` in the header), so correctness matters more than sophistication. Watch the hole semantics: holes are returned by setting physical cluster/block to zero and optionally reporting length separately. Also note the deliberate dropping/reacquiring of `ip_alloc_sem` around `fiemap_fill_next_extent()` to avoid deadlock on page fault.
