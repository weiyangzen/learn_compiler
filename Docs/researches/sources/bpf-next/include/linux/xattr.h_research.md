# Research: sources/bpf-next/include/linux/xattr.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/xattr.h`
- Purpose: VFS-facing extended attribute declarations plus simple in-memory xattr helpers.
- Important symbols: `struct xattr_handler` defines per-namespace matching and `get`/`set`/`list` hooks; `struct xattr` is a simple name/value pair; `is_posix_acl_xattr()` recognizes ACL attribute names; `xattr_handler_can_list()` centralizes handler listability checks.
- VFS API surface: declares `vfs_getxattr`, `vfs_setxattr`, `vfs_removexattr`, list helpers, and locked/noperm variants. `xattr_full_name()` and `xattr_prefix()` support namespace composition.
- Simple xattr storage: `struct simple_xattrs` wraps an `rhashtable`; `struct simple_xattr` stores name plus counted flexible-array value; limits are modeled by `struct simple_xattr_limits` with count and byte totals. Helpers cover alloc/free/get/set/list/add and lazy allocation.
- Configuration/ABI details: `XATTR_ARGS_SIZE_VER0` / `XATTR_ARGS_SIZE_LATEST` version constants look like userspace ABI sizing hooks. `value[] __counted_by(size)` documents bounds to the compiler/hardening tooling.
- Dependencies: `slab`, `spinlock`, `mm`, `rhashtable`, `user_namespace`, and UAPI `linux/xattr.h`.
- Risks: listability and namespace permission logic are only partly visible here; wrong handler matching or prefix assumptions can cause exposure bugs. The “simple” helpers impose hard limits (`SIMPLE_XATTR_MAX_NR`, `SIMPLE_XATTR_MAX_SIZE`) that callers must honor. Memory ownership is explicit and important, especially with RCU-free paths.
- Study notes: this header is split between VFS contract declarations and a reusable lightweight backing store. The `DEFINE_CLASS(simple_xattr, ...)` and `DEFINE_CLASS(simple_xattrs, ...)` macros show the kernel’s scoped cleanup pattern for these objects.
