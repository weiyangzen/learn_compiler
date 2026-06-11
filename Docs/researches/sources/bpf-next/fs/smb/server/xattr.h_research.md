# Research: sources/bpf-next/fs/smb/server/xattr.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/xattr.h`
- Purpose: on-disk/xattr metadata schema definitions used to emulate Windows semantics and interoperate with Samba.
- Important symbols/configuration: `xattr_dos_attrib` for DOS attrs and timestamps; POSIX ACL hash model `xattr_smb_acl` and `xattr_acl_entry`; `xattr_ntacl` containing encoded NT security descriptor plus SHA-256 hashes; xattr names `XATTR_NAME_DOS_ATTRIBUTE`, `XATTR_NAME_STREAM`, `XATTR_NAME_SD`.
- Dependencies: depends on Linux xattr namespace prefixes and fixed-size hash assumptions.
- Integration role: schema contract consumed by VFS NDR encoding/decoding and alternate-stream/NTACL persistence code.
- Risks: compatibility claims with Samba mean layout changes are effectively on-disk ABI changes; `XATTR_SD_HASH_SIZE` is 64 even though SHA-256 is 32 bytes, so external encode/decode behavior should be checked rather than assumed from the constant alone.
- Study notes: this header explains why ksmbd stores Windows metadata in xattrs instead of only in inode mode bits.
