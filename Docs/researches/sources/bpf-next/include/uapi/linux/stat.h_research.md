# Research: sources/bpf-next/include/uapi/linux/stat.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/stat.h`
Purpose: userspace file mode macros plus the `statx()` ABI. Important symbols: classic `S_IF*`/`S_IS*`/permission bits gated for non-glibc or old-glibc builds, `struct statx_timestamp`, `struct statx`, request mask bits `STATX_*`, and attribute flags `STATX_ATTR_*`; depends on `<linux/types.h>`. Integration role: newer extended file metadata interface with explicit capability masking and y2038-safe timestamps. Risks/study: `stx_mask` semantics are subtle, several fields are conditionally meaningful, and struct expansion is clearly planned via spare fields.
