# Research: sources/bpf-next/include/linux/hfs_common.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hfs_common.h`
- Purpose: shared on-disk format definitions for HFS and HFS+, including superblocks, B-tree keys/records, catalog/extents/attributes layouts, and filesystem magic/constants.
- Important symbols: block/magic constants (`HFS_MDB_BLK`, `HFSPLUS_VOLHEAD_SIG`), CNID constants, filename/string structs (`hfs_name`, `hfsplus_unistr`), fork/extent structs, classic HFS metadata (`hfs_mdb`) and HFS+ volume header (`hfsplus_vh`), catalog/extents/attr keys and record unions, and many bitfield macros for volume/file flags.
- Dependencies/integration: uses kernel endian types (`__be16/__be32/__be64`), `__packed`, and `struct_group_attr`; this header is ABI-like for filesystem parsing and serialization, so field order/packing is critical for block I/O code.
- Risks: duplicated protocol knowledge and dense constant space make misuse easy; endian conversion is entirely caller-side; variable-length “key”/“string” records require careful size calculations; any layout drift would corrupt on-disk interoperability.
- Study notes: treat this as the canonical HFS/HFS+ wire-format contract; focus on how catalog keys differ between HFS and HFS+, how forks/extents are embedded, and which fields are fixed-size versus length-prefixed.
