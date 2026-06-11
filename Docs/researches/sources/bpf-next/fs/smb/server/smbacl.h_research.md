# Research: sources/bpf-next/fs/smb/server/smbacl.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/smbacl.h`
- Purpose: declarations and shared structs for SMB ACL/security-descriptor translation.
- Important symbols/configuration: SD control flag macros (`DACL_PRESENT`, `SELF_RELATIVE`, `DACL_AUTO_INHERITED`, etc.); `struct smb_fattr` as the intermediate Linux-facing security container; `struct posix_acl_state` and related helper arrays; inline idmap-aware translators `posix_acl_uid_translate()` and `posix_acl_gid_translate()`.
- Dependencies: depends on common SMB ACL wire definitions, Linux POSIX ACL APIs, mount idmapping, and tree connect types.
- Integration role: defines the conversion contract used by `smbacl.c`, VFS xattr code, and any caller constructing or applying NT security descriptors.
- Risks: `smb_fattr` carries both Unix mode and POSIX ACL pointers, so callers must release `cf_acls`/`cf_dacls`; SD flag values must stay wire-compatible.
- Study notes: read alongside `smbacl.c` and `xattr.h`; the inline translators explain how idmapped mounts affect ACL user/group IDs.
