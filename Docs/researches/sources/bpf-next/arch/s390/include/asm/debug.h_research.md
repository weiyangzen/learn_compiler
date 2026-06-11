# Research: sources/bpf-next/arch/s390/include/asm/debug.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/debug.h`
Purpose/role: full API for the s390 debug facility (“s390dbf”), including data structures, debug views, event/exception write helpers, debugfs exposure, and static early-boot trace area support. Core items are `debug_info_t`, `struct debug_view`, the `debug_*_event/exception()` helpers, and `DEFINE_STATIC_DEBUG_INFO`.

Dependencies/integration: uses spinlocks, refcounts, debugfs dentries, initcalls, and optional early static buffers before dynamic registration. Risks/study notes: formatted logging stores raw arguments rather than rendered strings in some paths, early static areas have fixed temporary geometry, and many helpers silently no-op when level gating or page counts disable logging.
