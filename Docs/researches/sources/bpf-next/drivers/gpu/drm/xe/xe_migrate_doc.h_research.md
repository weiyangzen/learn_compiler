# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_migrate_doc.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_migrate_doc.h`
- Purpose: design note for the migrate layer rather than executable code.
- Important symbols/configuration: documents the special self-referential migration VM, the reserved PT slots for copy/clear and bind work, and the two-batch model for bind and copy/clear jobs with ring-driven TLB invalidation between phases.
- Dependencies/integration/risks: useful for reading `xe_migrate.c`; it explains why async bind suballocation exists and why copy/clear are chunked, but some comments are stale or forward-looking (`TODO`, “future work”), so implementation should be treated as authoritative.
