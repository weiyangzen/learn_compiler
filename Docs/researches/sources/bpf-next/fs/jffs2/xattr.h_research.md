# Research: sources/bpf-next/fs/jffs2/xattr.h

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jffs2/xattr.h`
- Purpose: public xattr subsystem declarations and data layout for JFFS2. Important symbols are datum/ref flags (`JFFS2_XFLAGS_*`), `struct jffs2_xattr_datum`, `struct jffs2_xattr_ref`, `XREF_DELETE_MARKER`, and the CONFIG-gated API surface for init/build/GC/get/set/list operations.
- Dependencies/integration/risk: bridges the subsystem into the rest of JFFS2 via forward declarations and `xattr_handler` exports, while compiling to no-op macros when `CONFIG_JFFS2_FS_XATTR` is off. Study note: the union fields in `jffs2_xattr_ref` intentionally change meaning between scan/build time and steady state, which is easy to misuse.
