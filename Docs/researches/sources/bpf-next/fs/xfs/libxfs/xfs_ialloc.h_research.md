# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ialloc.h

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ialloc.h`
- Purpose: public header for inode allocation/mapping APIs and supporting types.
- Important symbols/configuration: `XFS_INODE_BIG_CLUSTER_SIZE`, `struct xfs_icluster` (reports whether a freed inode chunk record was deleted and its sparse allocation bitmap), `xfs_make_iptr`, and prototypes for `xfs_dialloc`, `xfs_difree`, `xfs_imap`, AGI logging/reads, inobt record helpers, inode init, geometry setup, and shrink checking.
- Dependencies: depends on `struct xfs_mount`, `xfs_buf`, `xfs_trans`, `xfs_perag`, `xfs_btree_cur`, and the inobt incore record type from format headers.
- Integration role: declares the entry points used by higher-level inode lifecycle code and by btree/repair/geometry code that needs inode allocation services.
- Risks: very thin, but it exposes interfaces where caller context matters a lot: transaction ownership, AGI buffer lifetime, and untrusted inode lookup flags are all enforced in implementation rather than type signatures.
- Study notes: use this as the roadmap for `xfs_ialloc.c`; the prototypes cluster naturally into allocation, free, lookup, verification, and geometry responsibilities.
