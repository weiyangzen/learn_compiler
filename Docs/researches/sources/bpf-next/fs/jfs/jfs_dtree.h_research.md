# Research: sources/bpf-next/fs/jfs/jfs_dtree.h

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_dtree.h`
- Purpose: defines the on-disk/in-memory directory tree layout, slot formats, sizing macros, persistent directory-table entries, and the public dtree API.
- Important symbols: `struct dtslot`, `struct idtentry`, `struct ldtentry`, `struct dir_table_slot`, `dtroot_t`, `dtpage_t`; macros `NDTINTERNAL`, `NDTLEAF[_LEGACY]`, `DT_GETSTBL`, `DO_INDEX`, `DTSaddress`, `addressDTS`.
- Configuration: `DO_INDEX(INODE)` is keyed off `JFS_DIR_INDEX`; legacy vs indexed leaf formats differ in name payload (`DTLHDRDATALEN_LEGACY` vs `DTLHDRDATALEN`); `DIREND` is `INT_MAX`.
- Dependencies: includes `jfs_btree.h`; uses `pxd_t`, `tid_t`, `component_name`, and `JFS_SBI/JFS_IP`-reachable state from other headers.
- Integration role: this header is ABI-critical because the C code copies these structures directly into inode inline storage and external directory pages.
- Risks: comments assume exact 32-byte slot packing and fixed slot counts; any struct/layout drift would corrupt on-disk interpretation. The address split across `addr1/addr2` in `dir_table_slot` is also easy to mishandle.
- Study notes: compare `dtroot_t` vs `dtpage_t`; the root is a compressed special case, while normal pages reserve part of the slot array for `stbl`.
