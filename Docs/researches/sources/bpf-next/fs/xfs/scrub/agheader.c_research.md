# Research: sources/bpf-next/fs/xfs/scrub/agheader.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/agheader.c`

Purpose: Scrubs XFS allocation-group headers and secondary superblocks, validating on-disk AG metadata against mount-time geometry, per-AG cached state, and related btrees/rmap state.

Important symbols/configuration:
- `xchk_setup_agheader` enables drain gates when intent draining is needed, then reuses filesystem scrub setup.
- `xchk_superblock` validates secondary superblocks only (`agno == 0` skipped), comparing many fields against `mp->m_sb` and distinguishing corruption vs preen-worthy drift.
- `xchk_superblock_ondisk_size` derives the valid serialized superblock length from feature flags such as `zoned`, `metadir`, `metauuid`, `crc`, `logv2`, `sector`.
- `xchk_agf`, `xchk_agfl`, `xchk_agi` validate AGF/AGFL/AGI structure, counters, roots, levels, and in-core `perag` mirrors.
- Xref helpers like `xchk_agf_xref_*`, `xchk_agi_xref_*`, `xchk_superblock_xref`, `xchk_agfl_block_xref` compare headers against freespace, inode, rmap, refcount state.

Dependencies/integration:
- Relies heavily on scrub framework state in `struct xfs_scrub` and per-AG state in `sc->sa`.
- Uses low-level XFS readers/verifiers such as `xfs_sb_read_secondary`, `xchk_ag_read_headers`, `xfs_alloc_read_agfl`, `xfs_perag_get`, `xfs_verify_agbno`, `xfs_verify_agino_or_null`.
- Integrates with btree cursors initialized through `xchk_ag_btcur_init` and cross-reference helpers from other scrub modules.

Risks:
- Feature-dependent field validation is subtle; `metadir`, `crc`, `reflink`, `rmapbt`, `finobt`, `lazysbcount` change which fields are required, zeroed, or only preen-checked.
- AGFL validation treats duplicates and invalid agbnos as corruption; ordering and count logic depend on `agf_flfirst/fllast/flcount`.
- `xchk_iunlink` trusts AGI locking to make unlinked-list traversal stable; any mismatch between cached inode state and AGI is treated as corruption.

Study notes:
- Good entry points are `xchk_superblock`, `xchk_agf`, `xchk_agfl`, `xchk_agi`.
- The main pattern is: read header, do structural checks, compare with in-core counters, then cross-reference via other metadata indexes.
- Pay attention to where code calls `xchk_block_set_corrupt` vs `xchk_block_set_preen`; that distinction encodes repair policy.
