# Research: sources/bpf-next/fs/9p/Kconfig

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/Kconfig`
- Purpose: declares the 9P filesystem option plus optional FS-Cache, POSIX ACL, and security-label support.
- Dependencies/integration: `9P_FS` depends on `NET_9P` and selects `NETFS_SUPPORT`; ACL/security options widen VFS/xattr behavior. Study note: the ACL option is separate from the runtime `posixacl` mount flag, so support must exist at both build and mount time.
