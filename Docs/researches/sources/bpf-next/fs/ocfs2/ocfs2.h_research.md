# Research: sources/bpf-next/fs/ocfs2/ocfs2.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/ocfs2.h`
Purpose: central in-kernel OCFS2 internal header defining runtime state, lock structures, mount/recovery flags, metadata-cache helpers, and many filesystem feature/geometry inline helpers.

Important symbols/configuration:
- Core runtime structs: `struct ocfs2_caching_info`, `struct ocfs2_lock_res`, `struct ocfs2_orphan_scan`, `struct ocfs2_super`, quota/recovery-related forward declarations.
- Lock state bits such as `OCFS2_LOCK_BUSY`, `OCFS2_LOCK_BLOCKED`, `OCFS2_LOCK_LOCAL`, `OCFS2_LOCK_PENDING`.
- Mount options enum (`OCFS2_MOUNT_*`) and readonly/error flags (`OCFS2_OSB_*`).
- Feature probes: `ocfs2_supports_inline_data()`, `ocfs2_supports_xattr()`, `ocfs2_supports_indexed_dirs()`, `ocfs2_supports_append_dio()`, `ocfs2_refcount_tree()`.
- Link count helpers used heavily by `namei.c`: `ocfs2_read_links_count()`, `ocfs2_set_links_count()`, `ocfs2_add_links_count()`.
- Geometry/translation helpers for clusters, blocks, bytes, pages, sectors, plus little-endian bit operations.

Dependencies:
- Pulls in `ocfs2_fs.h`, `ocfs2_lockid.h`, `ocfs2_ioctl.h`, plus cluster stack, blockcheck, reservations, and filecheck headers.
- Depends on JBD2, workqueues, krefs, mutex/spinlock primitives.

Integration role:
- Runtime backbone for nearly every OCFS2 source file.
- Connects VFS state to cluster membership, journal/recovery machinery, and lock resources.
- Supplies the inline policy checks that alter namespace behavior, e.g. indexed-dir link limits or inline-data directory creation.

Risks:
- `struct ocfs2_super` is large and concurrency-heavy; many fields have comments describing required locks. Those are correctness-critical.
- Feature-flag helpers directly gate format behavior; mismatches between on-disk flags and runtime code paths would be severe.
- Bit/geometry helpers are small but foundational; off-by-one or endian mistakes here would corrupt allocation or metadata traversal.

Study notes:
- For namespace work, focus on `ocfs2_super`, link-count helpers, mount feature probes, and `ocfs2_mount_local()`.
- The comments around locking discipline are high-value for understanding why `namei.c` takes specific locks.
