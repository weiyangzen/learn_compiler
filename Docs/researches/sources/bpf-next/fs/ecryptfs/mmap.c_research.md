# Research: sources/bpf-next/fs/ecryptfs/mmap.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/ecryptfs/mmap.c`
- Purpose: address-space operations for encrypted file data: reading, write-begin/end, writeback encryption, metadata-header/xattr presentation, and block mapping.
- Important symbols: `ecryptfs_aops`, `ecryptfs_writepages()`, `ecryptfs_read_folio()`, `ecryptfs_write_begin()/write_end()`, `ecryptfs_copy_up_encrypted_with_header()`, inode-size metadata writers, and `ecryptfs_xattr_cache`.
- Dependencies/integration: sits on top of lower-file I/O helpers from `read_write.c` plus crypto helpers such as `ecryptfs_encrypt_page()`, `ecryptfs_decrypt_page()`, `ecryptfs_write_header_metadata()`, and xattr helpers. Behavior branches on `crypt_stat->flags` for plain/encrypted/view-as-encrypted/xattr-metadata modes.
- Risks: partial-page handling is subtle; zero-fill and truncate logic must preserve holes and EOF semantics. `ecryptfs_bmap()` carries an in-code warning: behavior is intentionally imperfect, buffer-head compatibility is legacy, and non-`CONFIG_BLOCK` builds are problematic.
- Study notes: key split is “upper decrypted view” vs “lower encrypted storage”. For encrypted-view mode with metadata in xattrs, the code synthesizes header extents on reads/writes rather than exposing raw lower-file bytes directly.
