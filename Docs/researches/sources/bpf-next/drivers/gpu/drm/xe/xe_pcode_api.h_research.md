# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pcode_api.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pcode_api.h`
- Purpose: internal register and mailbox command definitions for PCODE.
- Important symbols: `PCODE_MAILBOX`, `PCODE_DATA0/1`, error/status bits, min-frequency table commands, power/thermal/late-binding/frequency-config commands, scratch register bitfields.
- Dependencies/integration: consumed only by `xe_pcode.c` and likely other low-level firmware helpers.
- Risks/study notes: this is ABI-critical hardware encoding; bitfield meanings are platform/firmware facing and should not be duplicated elsewhere.
