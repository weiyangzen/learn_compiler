# Research: sources/bpf-next/fs/xfs/libxfs/xfs_alloc_btree.c

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_alloc_btree.c`
- Purpose: bnobt/cntbt cursor operations, verification, and staging/commit support for the free-space btrees.
- Important symbols: `xfs_bnobt_ops` and `xfs_cntbt_ops` define the btree vtable; `xfs_bnobt_init_cursor` / `xfs_cntbt_init_cursor` create cursors; `xfs_allocbt_alloc_block` / `xfs_allocbt_free_block` source btree blocks from the AGFL; `xfs_allocbt_verify` plus `xfs_bnobt_buf_ops` / `xfs_cntbt_buf_ops` validate on-disk btree blocks; `xfs_allocbt_commit_staged_btree` installs rebuilt roots.
- Dependencies: built on the generic XFS btree framework, AGF state, AGFL allocation/free helpers, busy-extent tracking, and per-AG level caches.
- Integration role: this is the btree backend that `xfs_alloc.c` uses for all free-space lookups and updates. It also participates in online repair/rebuild flows through staged roots and relaxed verifier checks against repair heights.
- Risks: verifier logic must tolerate special states such as growfs and log recovery where per-AG state is incomplete; root-level changes update both AGF and `pag` cached levels; freeing/allocating btree blocks must keep `m_allocbt_blks` and busy extent tracking synchronized.
- Study notes: compare `xfs_bnobt_ops` vs `xfs_cntbt_ops`; they share most mechanics, differing mainly in key ordering and high-key generation.
