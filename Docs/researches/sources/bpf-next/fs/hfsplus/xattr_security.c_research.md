# Research: sources/bpf-next/fs/hfsplus/xattr_security.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hfsplus/xattr_security.c`
- Purpose: `security.*` namespace adapter and inode-creation security label initialization for HFS+.
- Important symbols: `hfsplus_security_getxattr()`, `hfsplus_security_setxattr()`, `hfsplus_initxattrs()`, `hfsplus_init_security()`, and exported `hfsplus_xattr_security_handler`.
- Dependencies: Linux LSM/security API (`security_inode_init_security`), HFS+ generic xattr helpers, and `NLS_MAX_CHARSET_SIZE` sizing for temporary name buffers.
- Integration role: translates VFS/LSM security xattr requests into HFS+’s generic xattr storage, and applies initial security labels during inode creation.
- Risks/study notes: `hfsplus_initxattrs()` skips empty names and constructs full `"security." + name` strings manually with `strcpy`; correctness depends on upstream xattr names fitting the fixed max-length buffer.
