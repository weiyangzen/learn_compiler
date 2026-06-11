# Research: sources/bpf-next/fs/ocfs2/ocfs2_trace.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/ocfs2_trace.h`
Purpose: declares OCFS2 tracepoints for most subsystems, including rich coverage of namespace, allocation, journaling, xattr, quota, and recovery paths.

Important symbols/configuration:
- Reusable event classes such as `ocfs2__int`, `ocfs2__ull`, `ocfs2__dentry_ops`, `ocfs2__file_ops`, `ocfs2__xattr_find`.
- Namei-relevant trace events: `ocfs2_lookup`, `ocfs2_mknod`, `ocfs2_link`, `ocfs2_unlink_noent`, `ocfs2_double_lock`, `ocfs2_rename`, `ocfs2_create_symlink_data`, `ocfs2_blkno_stringify`, `ocfs2_orphan_add_*`, `ocfs2_orphan_del`.
- Ends with `TRACE_INCLUDE_PATH .`, `TRACE_INCLUDE_FILE ocfs2_trace`, and `#include <trace/define_trace.h>` to emit trace definitions.

Dependencies:
- Linux tracepoint infrastructure.
- References many OCFS2 types and constants indirectly through event prototypes.

Integration role:
- Observability layer for the filesystem; `namei.c` uses these tracepoints at entry, exit, and exceptional branches.
- Useful for reconstructing cluster namespace races and journaled metadata flows without invasive debugging.

Risks:
- Trace prototype changes are source-level instrumentation churn across many call sites.
- Event payloads include names, block numbers, pointers, and modes; consistency matters for tooling.
- Because the header is huge and centrally included, accidental breakage has wide compile impact.

Study notes:
- For this work item, focus on the `fs/ocfs2/namei.c` subsection to map tracepoints to concrete namespace operations.
- The event class macros reduce repetition and show which arguments are considered operationally important.
