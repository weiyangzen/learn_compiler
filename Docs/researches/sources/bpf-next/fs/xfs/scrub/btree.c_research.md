# Research: sources/bpf-next/fs/xfs/scrub/btree.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/btree.c`
- Purpose: generic XFS scrub walker for on-disk btrees. It validates ordering, parent/child key relationships, sibling links, block ownership, min-record rules, and then dispatches record-specific checking through `xchk_btree_rec_fn`.
- Key symbols: `__xchk_btree_process_error` normalizes operational/verifier errors into scrub flags; `xchk_btree_set_corrupt` / `_xref_set_corrupt` / `_set_preen` mark outcomes; `xchk_btree_rec`, `xchk_btree_key`, `xchk_btree_block_keys`, and `xchk_btree_block_check_siblings` enforce structural invariants.
- Traversal core: `xchk_btree()` allocates a variable-sized `struct xchk_btree`, loads the root, performs explicit level-by-level descent using `cur->bc_levels[level].ptr`, and calls `scrub_rec` for each leaf record.
- Dependencies: heavily coupled to `struct xfs_btree_cur` ops (`recs_inorder`, `keys_inorder`, `init_key_from_rec`, `get_minrecs`, etc.), buffer verification via `xchk_buffer_recheck`, and cross-reference helpers in `common.c` such as `xchk_ag_init_existing` and AG cursor setup in `sc->sa`.
- Integration role: this is the reusable backbone for many scrubbers; btree-specific scrubbers supply the cursor, owner info, and record callback while this file handles generic topology and metadata consistency checks.
- Risks: it treats verifier/media errors as scrub findings instead of fatal returns, so callers must inspect `sm_flags`; owner cross-checks for bnobt/rmapbt are deferred via `to_check` because self-xref can alias cursors; inode-rooted btrees have special-case minrecs/root-pointer logic, including a compatibility exception for historical attr-fork bmap layout bugs.
- Study notes: pay attention to the distinction between “corrupt in the scanned structure” (`CORRUPT`) and “cross-reference failure” (`XFAIL` / `XCORRUPT`), and to overlapping btrees where both low and high keys are validated.
