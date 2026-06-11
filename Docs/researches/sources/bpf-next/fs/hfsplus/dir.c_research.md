# Research: sources/bpf-next/fs/hfsplus/dir.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/dir.c`
- Purpose: HFS+ directory VFS layer, including lookup, readdir, hardlinks, symlinks, special files, unlink/rmdir, and rename.
- Important symbols: `hfsplus_lookup()` resolves names and follows hidden-directory hardlink indirection; `hfsplus_readdir()` validates typed catalog records and emits converted Unicode names; `hfsplus_link()/unlink()` implement HFS+ hardlinks using hidden directory records and `d_fsdata` CNIDs; `hfsplus_mknod()/create()/mkdir()/symlink()/rename()` bridge VFS operations to catalog updates.
- Dependencies/integration: depends on catalog helpers, Unicode conversion, xattr security initialization, and `hfsplus_cat_write_inode()` persistence of metadata-tree changes. The directory-private cursor `hfsplus_readdir_data` is updated under `open_dir_lock`.
- Risks/study notes: hardlink handling is the most nontrivial integration point; visible dentries may reference auxiliary hidden-directory records rather than the inode’s main CNID. `d_fsdata` is semantically significant here, not just cache scratch space.
