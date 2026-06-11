# Research: sources/bpf-next/include/uapi/linux/xattr.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/xattr.h`
Purpose: exported xattr flags, optional syscall argument struct, namespace prefixes, and well-known attribute names. Important symbols are `XATTR_CREATE`, `XATTR_REPLACE`, `struct xattr_args` gated by `__UAPI_DEF_XATTR`, namespace prefix constants, and security/system attribute names like `XATTR_NAME_SELINUX`/`XATTR_NAME_POSIX_ACL_ACCESS`. Dependencies: `linux/libc-compat.h`, `linux/types.h`; integration role is userspace/kernel naming and syscall ABI. Risk/study note: some content is conditional on libc-compat macros, so inclusion context changes visible definitions.
