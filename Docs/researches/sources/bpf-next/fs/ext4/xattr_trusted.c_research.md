# Research: sources/bpf-next/fs/ext4/xattr_trusted.c

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/ext4/xattr_trusted.c`
- Purpose: handler for `trusted.*` ext4 xattrs.
- Important symbols: `ext4_xattr_trusted_list()` exposes names only to `CAP_SYS_ADMIN`; `ext4_xattr_trusted_get/set()` dispatch to generic ext4 helpers with `EXT4_XATTR_INDEX_TRUSTED`; `ext4_xattr_trusted_handler` publishes `XATTR_TRUSTED_PREFIX`.
- Dependencies/integration: standard VFS xattr handler registration plus Linux capability checks.
- Risks: list visibility is capability-gated, but get/set authorization beyond this shim depends on the surrounding VFS/ext4 enforcement path.
- Study notes: another namespace adapter; compare with `user` and `hurd` handlers to see how ext4 separates per-prefix policy from common storage code.
