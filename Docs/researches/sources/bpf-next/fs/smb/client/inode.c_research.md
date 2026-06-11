# Research: sources/bpf-next/fs/smb/client/inode.c

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/inode.c`
- Purpose: core inode/metadata bridge for the SMB client. It converts wire/query results into `struct cifs_fattr`, applies them to VFS inodes, chooses inode/file ops, manages inode lookup/collision handling, and implements large parts of unlink/mkdir/rmdir/rename/getattr/setattr/revalidation.
- Important symbols/config: `cifs_fattr_to_inode()`, `cifs_get_fattr()`, `smb311_posix_info_to_fattr()`, `cifs_open_info_to_fattr()`, `cifs_iget()`, `cifs_root_iget()`, `cifs_revalidate_mapping()`, `cifs_setattr_*()`. Major mount/config branches are `CIFS_MOUNT_SERVER_INUM`, `CIFS_MOUNT_DYNPERM`, `CIFS_MOUNT_CIFS_ACL`, `CIFS_MOUNT_MODE_FROM_SID`, `CIFS_MOUNT_MF_SYMLINKS`, `CIFS_MOUNT_UNX_EMUL`, and `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`.
- Dependencies: heavy use of `server->ops`/`tcon->ses->server->ops`, `netfs` and `fscache`, reparse helpers, ACL helpers, cached-dir helpers, and Linux inode/pagecache APIs. Metadata paths differ across legacy Unix extensions, SMB3 POSIX extensions, and generic SMB file info.
- Integration role: this is the central metadata state machine for the client. Query/open/readdir paths funnel into `cifs_fattr`, then `update_inode_info()`/`cifs_fattr_to_inode()`, while VFS operations feed back into server `set_*`, `unlink`, `rename`, and size-changing calls.
- Risks/study notes: many correctness branches hinge on stale-cache avoidance, server inode numbers, delete-pending state, reparse-point parsing, and mode/nlink synthesis. Study the path `cifs_get_inode_info*()` -> `cifs_get_fattr()` -> `cifs_set_fattr_ino()` -> `update_inode_info()` -> `cifs_iget()/cifs_fattr_to_inode()` first, then the invalidation path `cifs_revalidate_dentry_attr()` -> `cifs_revalidate_mapping()`.
