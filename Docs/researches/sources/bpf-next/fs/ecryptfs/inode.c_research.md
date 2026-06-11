# Research: sources/bpf-next/fs/ecryptfs/inode.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/inode.c`
- Purpose: inode operations, lookup/interpose logic, create/remove/rename plumbing, upper/lower size translation, setattr/truncate handling, symlink translation, xattr passthrough, and ACL/fileattr forwarding.
- Important symbols/configuration: inode cache matching via `ecryptfs_inode_test()`/`ecryptfs_inode_set()`, interposition via `ecryptfs_interpose()` and `ecryptfs_lookup_interpose()`, create/init via `ecryptfs_do_create()` and `ecryptfs_initialize_file()`, size translation via `upper_size_to_lower_size()`, truncation in `__ecryptfs_truncate()`, filename-encrypted lookup in `ecryptfs_lookup()`, and exported inode ops tables for regular files, directories, and symlinks.
- Dependencies: lower VFS mutation helpers (`vfs_create`, `vfs_unlink`, `vfs_rename`, etc.), shared crypto metadata helpers, lower-file open helpers, xattr/ACL/fileattr VFS APIs, and address-space ops symbol `ecryptfs_aops`.
- Integration role: this file is the main VFS wrapping layer. It maps upper dentries/inodes onto lower objects, makes upper metadata mimic lower metadata, and invokes crypto initialization and metadata parsing at creation and lookup time.
- Risks: truncation logic is subtle because upper and lower sizes differ by headers/extents; metadata-read failures are sometimes intentionally downgraded to allow plaintext passthrough; encrypted filename lookup depends on correct mount-wide filename settings; casefolded lower directories are rejected outright.
- Study notes: regular-file lookup explicitly reads header/xattr metadata early through `ecryptfs_i_size_read()` so upper inode size can reflect decrypted size before normal IO begins.
