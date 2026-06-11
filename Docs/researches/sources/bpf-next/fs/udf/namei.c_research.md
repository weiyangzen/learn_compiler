# Research: sources/bpf-next/fs/udf/namei.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/namei.c`
- **Purpose:** UDF directory and namespace operations: lookup, create, link, unlink, mkdir/rmdir, rename, symlink creation, and exportfs file-handle support.
- **Key symbols:** `udf_fiiter_find_entry()` searches with `udf_fileident_iter`; `udf_fiiter_add_entry()` allocates or reuses `fileIdentDesc` slots and expands inline directories via `udf_expand_dir_adinicb()`; `udf_add_nondir()` wires a new inode into a directory entry; `udf_rename()` handles replacement, cross-directory moves, and `..` repair for moved directories; `udf_export_ops` implements NFS-style fh encode/decode.
- **Dependencies / integration:** Built around iterator helpers from `directory.c`, inode creation from `udf_new_inode()`, extent/block mapping helpers, filename conversion in `unicode.c`, and LVID unique IDs from `super.c`. It is the VFS-facing inode-operations layer for UDF directories.
- **Risks / study notes:** Many integrity checks defend against corrupted `icb.extLocation` values before unlink/rmdir/rename. Symlink encoding is limited to one block. `udf_encode_fh()` stores `parent_generation = inode->i_generation`, not the parent inode’s generation; that is worth verifying against expected exportfs semantics.
