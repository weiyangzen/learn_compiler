# Research: sources/bpf-next/fs/xfs/scrub/attr.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/attr.c`

Purpose: Scrubs inode extended-attribute metadata, including shortform and leaf/block formats, plus logical lookup of every attribute by name/hash.

Important symbols/configuration:
- `xchk_setup_xattr_buf` allocates/reallocates `xchk_xattr_buf` scratch space: used/free bitmaps, salvage name buffer, value buffer.
- `xchk_setup_xattr` optionally prepares repair state, preallocates maximum buffers under `XCHK_TRY_HARDER`, then locks inode contents.
- `xchk_xattr_actor` validates each attribute encountered by the xattr walk: flags, name validity, parent-pointer payload, successful lookup via `xfs_attr_get_ilocked`.
- `xchk_xattr_set_map` tracks byte ownership ranges inside shortform or leaf blocks.
- `xchk_xattr_block` and `xchk_xattr_rec` verify attr leaf structure, entry ordering, name/value placement, freemap consistency, and hashes.
- `xchk_xattr_check_sf` validates shortform packing and flags.

Dependencies/integration:
- Uses da-btree scrub framework (`xchk_da_btree`, `xchk_da_btree_hash`) and xattr walkers/listing helpers.
- Depends on `xfs_attr_*`, `xfs_parent_valuecheck`, and geometry from `mp->m_attr_geo`.
- Repair-related setup uses `xrep_setup_xattr`, but the visible file only scrubs.

Risks:
- Buffer sizing failures deliberately surface as `-EDEADLOCK` to trigger retry with maximal allocation; callers must understand that contract.
- `xchk_xattr_block` assumes `freemap` exists but allocation depends on `xchk_xattr_want_freemap`; setup paths must match usage.
- Parent-pointer attrs are special-cased and validated differently from ordinary attrs.

Study notes:
- This file mixes structural validation and semantic lookup validation.
- The two key invariants are internal leaf packing correctness and external retrievability through hash/name lookup.
