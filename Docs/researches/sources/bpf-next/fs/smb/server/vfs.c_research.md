# Research: sources/bpf-next/fs/smb/server/vfs.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/vfs.c`
- Purpose: VFS adaptation layer for ksmbd file, directory, xattr, ACL, DOS-attribute, path lookup, sparse/zeroing, copychunk, and directory entry attribute operations.
- Important symbols: path helpers `ksmbd_vfs_kern_path*()` and `ksmbd_vfs_kern_path_create()`; basic file ops `ksmbd_vfs_create/mkdir/read/write/fsync/remove/link/rename/truncate`; lock conflict helper `check_lock_range()`; xattr helpers `ksmbd_vfs_getxattr/setxattr/listxattr/remove_xattr`; NTACL and DOS attribute xattr encode/decode helpers; `ksmbd_vfs_copy_file_ranges()` for server-side copy; `ksmbd_vfs_fill_dentry_attrs()`/`ksmbd_vfs_init_kstat()` for query responses.
- Dependencies: Linux VFS/syscall-like helpers, oplock code, file cache, ACL translation, NDR encode/decode, stats counters, Unicode-aware caseless lookup, and share config flags for crossmnt / DOS attrs / NTACL behavior.
- Integration role: this is the main bridge from SMB semantics to Linux filesystem operations, including identity override flows from `smb_common.c` and metadata persistence via xattrs compatible with Samba.
- Risks: many paths are sensitive to mount idmaps, share flags, and stream-vs-regular file differences; case-insensitive lookup is implemented by directory scan fallback; xattr-backed alternate streams are capped by `XATTR_SIZE_MAX`; NTACL xattr validation depends on SHA-256 hashes of both security descriptor and POSIX ACL material.
- Study notes: split the file mentally into path lookup, data I/O, metadata/xattr, and ACL/SD helpers; `ksmbd_vfs_copy_file_ranges()` and `ksmbd_vfs_get_sd_xattr()` are especially protocol-visible.
