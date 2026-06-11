# Research: sources/bpf-next/fs/hfsplus/xattr.h

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hfsplus/xattr.h`
- Purpose: public interface for HFS+ xattr support across namespace-specific implementation files.
- Important symbols: exported handler declarations (`hfsplus_xattr_*_handler`), handler table `hfsplus_xattr_handlers[]`, and core APIs `__hfsplus_setxattr`, `hfsplus_setxattr`, `__hfsplus_getxattr`, `hfsplus_getxattr`, `hfsplus_listxattr`, `hfsplus_init_security`.
- Dependencies: Linux `struct xattr_handler` and VFS inode/dentry types via `<linux/xattr.h>` and transitive filesystem headers.
- Integration role: central contract used by `xattr.c` plus namespace wrappers in `xattr_user.c`, `xattr_trusted.c`, and `xattr_security.c`.
- Risks/study notes: this header exposes both prefix-free internal helpers and prefix-appending wrappers; callers must choose the right layer to avoid double-prefixing names.
