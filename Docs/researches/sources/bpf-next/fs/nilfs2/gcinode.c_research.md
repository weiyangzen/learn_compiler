# Research: sources/bpf-next/fs/nilfs2/gcinode.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/gcinode.c`
- Purpose/integration: creates and manages dummy “GC inodes” whose page caches temporarily hold blocks being relocated during garbage collection.
- Key symbols/deps: `nilfs_gccache_submit_read_data()`, `nilfs_gccache_submit_read_node()`, `nilfs_gccache_wait_and_mark_dirty()`, `nilfs_init_gcinode()`, and `nilfs_remove_all_gcinodes()`. Depends on `nilfs_grab_buffer()`, DAT translation, btnode submission, B-tree node validation, and GC inode lists in `struct the_nilfs`.
- Risks/study notes: GC buffers must not conflict in `b_assoc_buffers`; conflicts are treated as critical. Data and node paths differ: node reads reuse the B-tree node cache machinery, while data blocks are keyed by dummy offsets in the GC inode’s own mapping.
