# Research: sources/bpf-next/fs/jffs2/xattr.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jffs2/xattr.c`
- Purpose: implements JFFS2 extended-attribute storage, lookup, mutation, mount-time reconstruction, and GC. Core objects are `jffs2_xattr_datum` (deduplicated name/value payload), `jffs2_xattr_ref` (inode-to-datum link), and helpers such as `load_xattr_datum()`, `save_xattr_datum()`, `create_xattr_datum()`, `create_xattr_ref()`, `jffs2_build_xattr_subsystem()`, `jffs2_listxattr()`, `do_jffs2_getxattr()`, `do_jffs2_setxattr()`, and the GC entry points.
- Dependencies/integration/risk: tightly coupled to raw flash node formats (`jffs2_raw_xattr`, `jffs2_raw_xref`), node refs, CRC validation, reservation/write paths, inode caches, and `xattr_handler` dispatch. Concurrency is split between `xattr_sem` and `erase_completion_lock`; many helpers require a specific lock state and use list mutation plus refcounting, so ordering bugs, retry-path mistakes, or corruption handling (`JFFS2_XATTR_IS_CORRUPTED`, `JFFS2_XFLAGS_INVALID/DEAD`) are the main study risks.
