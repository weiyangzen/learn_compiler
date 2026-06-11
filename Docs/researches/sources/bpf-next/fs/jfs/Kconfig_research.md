# Research: sources/bpf-next/fs/jfs/Kconfig

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/Kconfig`
- Purpose: Kconfig surface for JFS. `JFS_FS` selects core dependencies (`BUFFER_HEAD`, `NLS`, `CRC32`, `LEGACY_DIRECT_IO`), while `JFS_POSIX_ACL`, `JFS_SECURITY`, `JFS_DEBUG`, and `JFS_STATISTICS` enable ACLs, security-label xattrs, debug logging, and `/proc` statistics.
- Dependencies/integration/risk: these symbols directly control compilation paths seen in headers and ops tables. Study note: ACL/security/debug behavior in the source is heavily CONFIG-dependent, so reading code without the Kconfig switches in mind can misrepresent reachable paths.
