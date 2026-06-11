# Research: sources/bpf-next/fs/adfs/inode.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/adfs/inode.c`
Purpose: implements ADFS inode instantiation, block mapping, address-space ops, mode/timestamp conversion, setattr, and writeback of directory-backed metadata. Key symbols: `adfs_get_block()`, `adfs_aops`, `adfs_atts2mode()/adfs_mode2atts()`, `adfs_adfs2unix_time()/adfs_unix2adfs_time()`, `adfs_iget()`, `adfs_setattr()`, `adfs_write_inode()`.
Dependencies: generic block helpers (`mpage_writepages`, `block_read_full_folio`, `cont_write_begin`, `generic_block_bmap`), ADFS-private helpers/macros such as `__adfs_block_map`, `ADFS_I`, `ADFS_SB`, `adfs_dir_update`, and directory/file op tables. Integration role: central bridge from ADFS on-disk object metadata to VFS inode state.
Risks: `adfs_get_block()` refuses true block creation (`-EIO`), so write support is partial and comments admit missing on-disk truncation; inode identity relies on parent/object IDs because the FS is “inode-less”, and comments explicitly say cross-directory rename is not handled. Study notes: time conversion is RISC OS epoch based and clamps pre-1970 timestamps to zero; `ia_valid & ATTR_UID/GID` is enforced against global mount UID/GID.
