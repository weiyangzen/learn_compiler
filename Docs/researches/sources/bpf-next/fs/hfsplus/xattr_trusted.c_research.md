# Research: sources/bpf-next/fs/hfsplus/xattr_trusted.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hfsplus/xattr_trusted.c`
- Purpose: `trusted.*` namespace adapter for HFS+ xattrs.
- Important symbols: `hfsplus_trusted_getxattr()`, `hfsplus_trusted_setxattr()`, and `hfsplus_xattr_trusted_handler`.
- Dependencies: generic HFS+ xattr helpers from `xattr.c` and Linux trusted-prefix constants.
- Integration role: thin namespace shim plugged into `hfsplus_xattr_handlers[]`.
- Risks/study notes: access control for trusted attributes is not here; enforcement happens in generic listing logic (`capable(CAP_SYS_ADMIN)`) and normal VFS permission paths.
