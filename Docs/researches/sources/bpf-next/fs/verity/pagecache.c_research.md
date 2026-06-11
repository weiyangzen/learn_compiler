# Research: sources/bpf-next/fs/verity/pagecache.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/pagecache.c`
Purpose: generic helpers for filesystems that store Merkle tree pages in the pagecache.

- Important symbols: `generic_read_merkle_tree_page()` reads a Merkle tree folio and returns the relevant page; `generic_readahead_merkle_tree()` kicks pagecache readahead if the target page is missing or not uptodate.
- Dependencies: standard pagecache/folio APIs and the filesystem’s chosen page index mapping for Merkle tree storage.
- Integration role: reduces boilerplate for filesystem `s_vop` implementations that map verity metadata into normal pagecache indices.
- Risks: callers must translate from tree-relative indices to actual inode pagecache indices themselves; locking expectation for `generic_readahead_merkle_tree()` is explicit via `invalidate_lock`.
- Study notes: small file, but important for understanding how fs-verity stays filesystem-agnostic while still leveraging common pagecache machinery.
