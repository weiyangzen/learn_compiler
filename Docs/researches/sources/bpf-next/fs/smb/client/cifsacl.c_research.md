# Research: sources/bpf-next/fs/smb/client/cifsacl.c

Source group: `group-003658-e92a64d15b98`
Grouped report: `Docs/researches/groups/group-003658-e92a64d15b98_research.md`

## `sources/bpf-next/fs/smb/client/cifsacl.c`
- Purpose: CIFS/SMB ACL translation layer between Windows security descriptors/SIDs/ACEs and Linux ownership, mode bits, and optional POSIX ACL interfaces.
- Important symbols: `sid_to_id()`, `id_to_sid()`, `parse_sec_desc()`, `build_sec_desc()`, `parse_dacl()`, `set_chmod_dacl()`, `cifs_acl_to_fattr()`, `id_mode_to_cifs_acl()`, plus well-known SID constants for `everyone`, `authusers`, Unix-mapped users/groups, and NFS-style mode/user/group SIDs.
- Dependencies/config: uses Linux keyrings via custom `cifs.idmap` key type for SID<->uid/gid upcalls, CIFS mount flags such as `CIFS_MOUNT_UID_FROM_ACL` and `CIFS_MOUNT_MODE_FROM_SID`, and legacy POSIX ACL paths gated by `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` and `CONFIG_CIFS_POSIX`.
- Integration role: sits on inode attribute fill/set paths, retrieving ACLs through `server->ops->{get_acl,get_acl_by_fid,set_acl}` and converting server security descriptors into `struct cifs_fattr` or back into wire-format NT security descriptors.
- Risks/study notes: this file is heavy on bounds-sensitive pointer arithmetic and mixed on-wire/native endianness; malformed ACL defense is concentrated in `validate_dacl()` and `dacl_offset_valid()`. `sid_to_id()` intentionally falls back to mount default uid/gid on mapping failure, so ownership errors may degrade silently rather than fail hard.
