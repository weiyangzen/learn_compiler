# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_uc.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_uc.h`
- Purpose: public lifecycle API for the UC aggregate.
- Important symbols: declarations for init/load/start/stop/suspend/reset/sanitize/wedge operations.
- Dependencies/integration: included by GT/device lifecycle code that drives UC state transitions.
- Risks/study notes: interface exposes sequencing-sensitive operations but does not document preconditions beyond names; the `.c` file defines the real stage ordering.
