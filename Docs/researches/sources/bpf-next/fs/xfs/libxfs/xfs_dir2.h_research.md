# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2.h

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2.h`
- Purpose: public directory API plus geometry/address conversion helpers for directory data structures.
- Important symbols: `enum xfs_dir2_fmt`, generic operations (`xfs_dir_{init,createname,lookup,removename,replace,canenter}`), conversion helpers (`xfs_dir2_{byte,db,da,dataptr}_*`), hook interfaces, and `struct xfs_dir_update`.
- Dependencies: includes both `xfs_da_format.h` and `xfs_da_btree.h`, so it bridges on-disk structure definitions with the shared Btree argument/state layer.
- Integration role: exposes both high-level directory interfaces and low-level arithmetic used by block/leaf/node implementations to translate between bytes, directory blocks, DA blocks, and dataptrs.
- Risks: almost all helpers assume a correctly initialized `xfs_da_geometry`; wrong `blklog/fsblog/blksize` values would skew every offset calculation. The optional hook API is compiled away when live hooks are disabled, so callers must not rely on side effects there.
- Study notes: the conversion helpers are foundational for interpreting all dir2 block code. The ASCII-CI helpers also matter because they change hash and compare behavior without changing on-disk name bytes.
