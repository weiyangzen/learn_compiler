# Research: sources/bpf-next/fs/xfs/scrub/dir.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dir.c`
- Purpose: directory scrubber that validates directory btree/hash structure, free-space metadata, name lookup behavior, child inode/type consistency, and parent-pointer backlinks.
- Setup and entry points: `xchk_setup_directory` optionally prepares repair state, then uses `xchk_setup_inode_contents`; `xchk_directory` is the main scrub flow.
- Directory entry validation: `xchk_dir_actor` checks inode number plausibility, name syntax, `.`/`..` semantics, hash lookup consistency through `xchk_dir_lookup`, child inode fetchability, filetype correctness, and optional parent-pointer backlink presence.
- DA-tree integration: `xchk_dir_rec` is the `xchk_da_btree` leaf callback for directory leaf blocks, validating hash order, dataptr mapping, data-block contents, entry tags, and recomputed name hashes.
- Free-space validation: `xchk_directory_data_bestfree`, `xchk_directory_leaf1_bestfree`, `xchk_directory_free_bestfree`, and `xchk_directory_blocks` verify bestfree arrays and free-block summaries against actual data/free blocks.
- Parent-pointer slow path: deferred dirents are stored in `xfarray`/`xfblob` when child locking fails; `xchk_dir_finish_slow_dirents` revalidates and checks them later after lock cycling.
- Dependencies: depends on DA scrubber, readdir helpers, parent-pointer lookup, temp storage helpers (`xfarray`, `xfblob`), inode lookup helpers from `common.c`, and directory-format readers.
- Risks: correctness under concurrency depends on revalidation when locks are dropped; zapped directories are treated as structurally unrecoverable during scrub; cross-tree references between metadata and normal directories are explicitly forbidden.
- Study notes: `xchk_dir_looks_zapped` is a key compatibility predicate used elsewhere to defer deeper checks until fork repair rebuilds the directory structure.
