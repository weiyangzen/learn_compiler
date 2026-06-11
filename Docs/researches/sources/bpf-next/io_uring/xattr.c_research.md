# Research: sources/bpf-next/io_uring/xattr.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/xattr.c`
- Purpose: async get/set xattr support for fd-based and pathname-based variants.
- Important symbols: `struct io_xattr`, cleanup/finish helpers, shared prep helpers `__io_getxattr_prep()` / `__io_setxattr_prep()`, public prep/issue pairs for `fgetxattr`, `getxattr`, `fsetxattr`, `setxattr`.
- Dependencies/integration: uses delayed pathname capture, kernel xattr import/copy helpers, VFS xattr operations, and per-request cleanup for allocated name/value buffers.
- Risks/study notes: both get and set paths allocate/copy kernel-side xattr metadata during prep and always force async; cleanup must free delayed filename, copied name, and optional value buffer.
