# Research: sources/bpf-next/include/uapi/linux/libc-compat.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/libc-compat.h`
- Purpose: coordination layer preventing duplicate/conflicting definitions between Linux UAPI headers and libc headers.
- Important symbols: the `__UAPI_DEF_*` guard macros for `if.h`, `in.h`, `in6.h`, and `xattr.h`.
- Dependencies/configuration: branches primarily on `__GLIBC__` and glibc include guards such as `_NET_IF_H`, `_NETINET_IN_H`, `_SYS_XATTR_H`; non-glibc libcs can predefine the same macros to opt out.
- Integration role: included early by conflict-prone UAPI headers so they can conditionally emit types/constants only when libc has not already done so.
- Risks: this is inclusion-order sensitive by design. If a libc does not participate correctly, duplicate definitions or ABI drift can still occur.
- Study notes: the long prologue explains the intended handshake. This file is policy, not just macros: first-inclusion order determines which side suppresses definitions.
