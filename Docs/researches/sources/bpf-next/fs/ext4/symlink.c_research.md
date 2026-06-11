# Research: sources/bpf-next/fs/ext4/symlink.c

Source group: `group-003575-08b60fa3bad0`
Grouped report: `Docs/researches/groups/group-003575-08b60fa3bad0_research.md`

## `sources/bpf-next/fs/ext4/symlink.c`
- Purpose: ext4 symlink inode operations, mainly handling fast symlinks, encrypted symlinks, and legacy inline/block-backed link retrieval.
- Important symbols/configuration:
  - `ext4_encrypted_get_link()` reads encrypted symlink payload either from in-inode fast symlink storage (`EXT4_I(inode)->i_data`) or block 0 via `ext4_bread()`, then delegates decode to `fscrypt_get_symlink()`.
  - `ext4_get_link()` handles non-encrypted block-backed or inline-data symlinks; for RCU pathwalk (`!dentry`) it uses `ext4_getblk(...CACHED_NOWAIT)` and returns `-ECHILD` if data is unavailable without blocking.
  - `ext4_encrypted_symlink_getattr()` layers `fscrypt_symlink_getattr()` on top of `ext4_getattr()`.
  - Exported ops tables: `ext4_encrypted_symlink_inode_operations`, `ext4_symlink_inode_operations`, `ext4_fast_symlink_inode_operations`.
- Dependencies/integration:
  - Depends on ext4 inode layout helpers (`ext4_inode_is_fast_symlink()`, inline-data helpers), buffer-head IO, VFS delayed-call cleanup, and fscrypt.
  - `simple_get_link` is used for fast symlinks already resident in inode memory.
- Integration role:
  - This file provides the symlink-specific inode operations selected elsewhere based on inode format and encryption state.
  - It is a small but important adaptation layer between ext4 storage formats and generic VFS symlink traversal.
- Risks:
  - RCU pathwalk behavior is delicate: returning `-ECHILD` is intentional when blocking IO would be required.
  - Corruption detection is minimal but explicit: missing block 0 for a non-fast symlink triggers `EXT4_ERROR_INODE(... "bad symlink.")` and `-EFSCORRUPTED`.
  - Inline symlink support is read-only compatibility code; comment says new inlined symlink creation is unsupported.
- Study notes:
  - Compare three storage cases: fast symlink, inline-data symlink, regular block-backed symlink.
  - The encrypted path differs mostly in handing plaintext recovery to fscrypt and in its custom getattr hook.
