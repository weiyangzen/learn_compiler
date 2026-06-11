# Research: sources/bpf-next/fs/smb/server/smbacl.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/smbacl.c`
- Purpose: converts between Windows security descriptors/DACLs and Linux uid/gid/mode/POSIX ACL state, and handles inherited ACL propagation and DACL-based permission checks.
- Important symbols: hard-coded well-known SIDs (`sid_everyone`, `creator_owner`, `sid_unix_*`, `sid_unix_NFS_*`); `compare_sids()`, `id_to_sid()`, `sid_to_id()` for identity translation; `parse_sec_desc()`/`build_sec_desc()` for NTSD decode/encode; `parse_dacl()` and `set_ntacl_dacl()` for DACL translation; `smb_inherit_dacl()` for inheritance; `smb_check_perm_dacl()` for runtime access evaluation; `set_info_sec()` applies owner/mode/POSIX ACL/xattr changes.
- Dependencies: uses `server_conf.domain_sid`, VFS SD xattr helpers, POSIX ACL APIs, mount idmapping translation, generic access mapping from `smb_common.c`, and share config flags for NTACL storage.
- Integration role: sits between SMB security info requests and Linux filesystem metadata, enabling Samba-compatible NTACL xattrs while still honoring POSIX ACLs and idmapped mounts.
- Risks: parsing is highly bounds-sensitive and must defend against malformed ACE/SID counts and offsets; owner/group/everyone ACE folding into mode bits can lose Windows semantics; default ACL synthesis for directories is subtle; `smb_check_perm_dacl()` mixes WinACL, maximal-access expansion, and POSIX ACL fallback.
- Study notes: follow `parse_sec_desc()` -> `parse_dacl()` for inbound ACLs and `build_sec_desc()` -> `set_mode_dacl()` / `set_ntacl_dacl()` for outbound ones; inheritance handling is worth comparing against Windows rules around `INHERIT_ONLY_ACE` and `NO_PROPAGATE_INHERIT_ACE`.
