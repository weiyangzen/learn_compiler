# Research: sources/bpf-next/fs/xfs/libxfs/xfs_da_format.h

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_da_format.h`
- Purpose: on-disk format definitions for DA nodes, directory blocks/leaves/free blocks, and attribute leaf/remote-value structures, including both legacy and CRC-enabled variants.
- Important symbols: magic numbers (`XFS_DA_NODE_MAGIC`, `XFS_DA3_NODE_MAGIC`, `XFS_DIR2/3_*`, `XFS_ATTR*_LEAF_MAGIC`), `struct xfs_da_blkinfo` / `xfs_da3_blkinfo`, node headers and entries, directory shortform/data/leaf/free layouts, attribute leaf layouts, and remote attr header `xfs_attr3_rmt_hdr`.
- Dependencies: this header is the ABI foundation for `xfs_da_btree.c`, `xfs_dir2*.c`, attr code, verifiers, and logging/checksum code. Many helpers assume these exact offsets and embedded-header relationships.
- Integration role: standardizes the v2/v3 on-disk layouts so higher layers can branch mostly on magic values while reusing common tree logic.
- Risks: this file is ABI-critical. The comments around flex-array conversions in `xfs_attr_leaf_entsize_{local,remote}` show that padding rules are encoded into disk format; changing struct definitions without preserving those formulas would silently corrupt interoperability. Endianness, packed structs, and checksum offsets are all significant.
- Study notes: the most important concepts are: shared `blkinfo` prefix for sibling links, v3 verification fields added without changing tree semantics, directory space partitioning (`DATA/LEAF/FREE`), and attribute leaf storage growing from opposite ends of the block.
