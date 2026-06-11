# Research: sources/bpf-next/fs/ext4/xattr_hurd.c

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/ext4/xattr_hurd.c`
- Purpose: xattr handler adapter for GNU/Hurd-prefixed ext4 attributes.
- Important symbols: `ext4_xattr_hurd_list()` only exposes names when mount option `XATTR_USER` is enabled; `ext4_xattr_hurd_get/set()` delegate to generic ext4 helpers with `EXT4_XATTR_INDEX_HURD`; `ext4_xattr_hurd_handler` publishes the handler table with `XATTR_HURD_PREFIX`.
- Dependencies/integration: plugs into `ext4_xattr_handler_map` / `ext4_xattr_handlers` in `xattr.c`; relies on VFS xattr handler callbacks and ext4 mount-option testing.
- Risks: policy is minimal and entirely mount-option based; there is no extra permission logic beyond the generic VFS/ext4 layers visible here.
- Study notes: this file is a thin namespace shim; compare with `xattr_user.c` because it follows the same enable/dispatch pattern.
