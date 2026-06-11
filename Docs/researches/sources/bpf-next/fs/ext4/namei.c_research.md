# Research: sources/bpf-next/fs/ext4/namei.c

Source group: `group-003574-ab1b04de7856`
Grouped report: `Docs/researches/groups/group-003574-ab1b04de7856_research.md`

## `sources/bpf-next/fs/ext4/namei.c`
- Purpose: ext4 directory namespace operations: lookup, indexed lookup, add/remove dirents, mkdir/rmdir, create/mknod/tmpfile/symlink/link, rename/cross-rename, plus directory block checksum handling.
- Important structures/symbols: htree index types (`dx_root`, `dx_node`, `dx_frame`, `dx_entry`, `dx_tail`), checksum helpers (`ext4_dirblock_csum_verify/set`, `ext4_dx_csum_verify/set`), lookup core (`__ext4_find_entry`, `ext4_dx_find_entry`, `dx_probe`), insertion/splitting (`add_dirent_to_buf`, `do_split`, `make_indexed_dir`, `ext4_dx_add_entry`), and rename state carrier `struct ext4_renament`.
- Dependencies: journaling/metadata dirties, fscrypt for encrypted names and symlinks, Unicode/casefold support, quota initialization, inline-data helpers, fast-commit tracking, directory hash computation, and VFS inode/dentry operations.
- Integration role: this file is the main bridge from VFS directory ops to ext4 on-disk dirents. `ext4_dir_inode_operations` wires the exported behaviors. It supports both linear directories and htree indexed directories, with fallback from corrupt DX trees to linear scans when safe.
- Correctness checks: directory block reads validate bounds, block type expectations, metadata checksums, and dirent layout; lookup rejects bad inode numbers and inconsistent encryption contexts; rename logic updates `..` for moved directories, link counts, fast-commit eligibility, and whiteout handling.
- Risks/study notes: very stateful code with many fallback paths; stale dirent pointers after indexed split or inline-to-block conversion are explicitly handled by relookup/reread paths; casefold+encryption introduces hash-vs-string comparison subtleties; checksum failures and `ERR_BAD_DX_DIR` are designed to avoid surfacing internal index corruption directly as user-visible “not found”.
