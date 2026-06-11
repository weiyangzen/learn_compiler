# Research: sources/bpf-next/fs/ext4/xattr_user.c

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/ext4/xattr_user.c`
- Purpose: handler for user-visible `user.*` ext4 xattrs.
- Important symbols: `ext4_xattr_user_list()` and `ext4_xattr_user_get/set()` are all gated by mount option `XATTR_USER`; operations delegate to generic ext4 helpers with `EXT4_XATTR_INDEX_USER`; `ext4_xattr_user_handler` publishes `XATTR_USER_PREFIX`.
- Dependencies/integration: standard VFS xattr handler path and ext4 mount-option parsing.
- Risks: if `XATTR_USER` is disabled, all access returns `-EOPNOTSUPP`; callers should distinguish this from missing attributes (`-ENODATA`).
- Study notes: simplest ext4 xattr handler variant; useful as the baseline before studying security/trusted behavior.
