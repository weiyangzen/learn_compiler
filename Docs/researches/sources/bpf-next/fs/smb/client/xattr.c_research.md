# Research: sources/bpf-next/fs/smb/client/xattr.c

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/client/xattr.c`
- Purpose: implements CIFS/SMB client extended attribute get/set/list handling, including pseudo-xattrs for DOS attributes and creation time plus security descriptor/ACL xattrs.
- Important symbols/configuration: pseudo-xattr names like `system.cifs_acl`, `system.smb3_ntsd_full`, `user.cifs.dosattrib`, `user.smb3.creationtime`; internal handler flag enum; handler table `cifs_xattr_handlers[]`; helpers `cifs_attrib_set/get`, `cifs_creation_time_set/get`, `cifs_xattr_set/get`, `cifs_listxattr`.
- Dependencies: VFS xattr handler API, CIFS mount/tcon/session plumbing, path builders (`alloc_dentry_path`, `build_path_from_dentry`), XID allocation, and server ops callbacks (`set_file_info`, `set_EA`, `query_all_EAs`, `set_acl`, `get_acl`).
- Integration role: bridges Linux xattr syscalls to SMB server capabilities and SMB-specific metadata. It also exposes compatibility aliases using `smb3.*` names while still wiring them to the same backend behavior as legacy `cifs.*` names.
- Risks: behavior varies strongly by mount flags and server op availability; unsupported paths return `-EOPNOTSUPP`. The attribute/time setters directly cast `value` to `__u32 *`/`__u64 *`, so they assume acceptable alignment for the architecture. Security descriptor handlers copy opaque blobs and depend on correct `aclflags` selection.
- Study notes: the file separates pseudo-xattrs from server-backed EAs. For security descriptors, `handler->flags` determines which `SECINFO`/`CIFS_ACL_*` bits are requested or set.
