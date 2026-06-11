# Research: sources/bpf-next/fs/xfs/scrub/dabtree.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dabtree.c`
- Purpose: generic scrub walker for XFS dir/attr DA btrees, including node blocks, attr leaves, dir leafn, and dir leaf1 blocks.
- Error/outcome handling: `xchk_da_process_error`, `xchk_da_set_corrupt`, and `xchk_da_set_preen` mirror the common scrub policy but report corruption in file-fork block coordinates.
- Verification strategy: `xchk_da_btree_buf_ops` multiplexes verifier callbacks so the scrubber can read mixed DA node and leaf1/leafn formats through one buffer interface.
- Structural checks: `xchk_da_btree_hash` enforces sorted hashes and parent upper-bound rules; `xchk_da_btree_ptr_ok` checks address bounds; sibling validation is done with `xfs_da3_path_shift` in `xchk_da_btree_block_check_sibling`.
- Traversal core: `xchk_da_btree_block` loads and interprets each block, validates owner, siblings, magic, levels, and parent hash expectations; `xchk_da_btree()` performs depth-first traversal and calls a caller-supplied record callback for leaves.
- Dependencies: relies on `xfs_da_state`, DA args/geometry, dir/attr buffer readers, DA verifiers/header decoders, and scrub buffer recheck support from `common.c`.
- Integration role: directory and xattr scrubbers reuse this walker to validate shared DA tree mechanics while implementing leaf-record-specific checks elsewhere.
- Risks: the walker assumes extents-backed DA structures only; attr trees cannot be absent, but data-fork leaf trees may legitimately be missing; `tree_level` tracking is subtle and corruption-sensitive.
- Study notes: leaf1 handling is the main specialization here because standard DA code does not treat leaf1 as a general DA tree block.
