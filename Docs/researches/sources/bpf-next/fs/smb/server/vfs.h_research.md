# Research: sources/bpf-next/fs/smb/server/vfs.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/vfs.h`
- Purpose: exported VFS helper API and shared structs for directory enumeration and file metadata formatting.
- Important symbols/configuration: stream type enum `DATA_STREAM`/`DIR_STREAM`; create-option constants; `struct ksmbd_dir_info`, `struct ksmbd_readdir_data`, and `struct ksmbd_kstat`; prototypes for all major VFS, xattr, ACL, SD, and path helpers.
- Dependencies: Linux file/path/ACL/unicode headers plus local ACL/xattr definitions.
- Integration role: central contract between SMB command handlers and the filesystem adaptation layer.
- Risks: many helpers assume callers understand ownership/lifetime rules for returned buffers, `struct path`, and ACL pointers.
- Study notes: useful as a map of VFS capabilities that SMB create/query/setinfo handlers can invoke.
