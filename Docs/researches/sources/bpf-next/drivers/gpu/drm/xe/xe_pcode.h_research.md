# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pcode.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pcode.h`
- Purpose: public PCODE API declarations and convenience macros.
- Important symbols: read/write/request functions, `xe_pcode_write()` wrapper, `PCODE_MBOX(...)`.
- Dependencies/integration: included by PM and other firmware-facing subsystems.
- Risks/study notes: timeout units differ by API (`timeout_ms` vs mailbox helper semantics); callers should use exported wrappers rather than building mailbox traffic manually.
