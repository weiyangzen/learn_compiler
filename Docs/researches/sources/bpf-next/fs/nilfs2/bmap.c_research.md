# Research: sources/bpf-next/fs/nilfs2/bmap.c

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nilfs2/bmap.c`
Purpose: common block-mapping core for NILFS2. It wraps either direct or B-tree mapping implementations behind `nilfs_bmap_operations`, adds DAT translation for virtual block numbers, manages conversion between small and large mapping formats, and provides synchronized mutation/query helpers.

Important symbols/configuration: read/query helpers (`nilfs_bmap_lookup_at_level`, `lookup_contig`, `seek_key`, `last_key`), mutators (`insert`, `delete`, `truncate`, `assign`, `mark`, `propagate`, `clear`), conversion helpers (`nilfs_bmap_do_insert`, `nilfs_bmap_do_delete`) that switch between direct and B-tree representation based on `bop_check_insert/delete`, and init/persistence helpers (`nilfs_bmap_read`, `write`, `init_gc`, `save`, `restore`). Allocation heuristics live in `nilfs_bmap_find_target_seq` and `nilfs_bmap_find_target_in_group`.

Dependencies/integration: depends on direct mapping, B-tree mapping, DAT translation, allocator support, and metadata types. `nilfs_bmap_read` selects pointer mode by inode number (`DAT`, `CPFILE`, `SUFILE`, `IFILE`, default), showing that the same abstraction serves different NILFS metadata/object classes.

Risks: the main subtlety is dual address-space behavior: for `NILFS_BMAP_USE_VBN`, results from backend lookup must be translated through DAT, and missing DAT entries are treated as corruption (`-EINVAL` -> `-EIO`). Representation conversion between direct and B-tree formats is automatic and stateful. All operations rely on `b_sem` for consistency, so callers must respect the concurrency model and avoid bypassing the wrapper APIs.

Study notes: read this file as an adapter/orchestrator, not the mapping algorithm itself. The key ideas are operation-table dispatch, DAT translation, and dynamic direct<->btree conversion.
