# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ialloc_btree.c

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ialloc_btree.c`
- Purpose: btree backend for inode allocation trees: primary inobt and free-inode finobt. It defines cursor ops, block allocation/free logic, verifiers, record/key transforms, sizing math, reserves, and cursor cache management.
- Important symbols/configuration: `xfs_inobt_ops` / `xfs_finobt_ops`, root setters (`xfs_inobt_set_root`, `xfs_finobt_set_root`), AGI block counters via `xfs_inobt_mod_blockcount`, block alloc/free helpers with reservation policy differences, buffer ops (`xfs_inobt_buf_ops`, `xfs_finobt_buf_ops`), cursor constructors, staged-tree commit, `xfs_inobt_maxrecs`, on-disk maxlevel calculations, `xfs_inobt_irec_to_allocmask`, `xfs_finobt_calc_reserves`, `xfs_iallocbt_calc_size`, and cursor-cache init/destroy.
- Dependencies: plugs into generic btree code (`xfs_btree_*`), AGI logging, allocation/free extent routines, health marking, AG group refs, buffer verifiers, and mount geometry from `M_IGEO(mp)`.
- Integration role: this is the policy/configuration layer that teaches the generic btree engine how inode records are packed, compared, verified, rooted in AGI, and space-reserved. `xfs_ialloc.c` relies on these cursor constructors and record helpers for every inode allocation/free path.
- Risks: finobt and inobt differ in reservation strategy and AGI root fields; mixing them up corrupts metadata. Verifier logic must match block header format and current feature set. `xfs_inobt_irec_to_allocmask` is core to sparse inode correctness and feeds both validation and freecount logic.
- Study notes: compare `xfs_inobt_ops` vs `xfs_finobt_ops` side by side; the differences reveal exactly what finobt adds. Also note the reserve accounting path: when inobt counts are supported, AGI fields become an authoritative fast path.
