# Research: sources/bpf-next/sound/firewire/cmp.h

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/cmp.h`
Purpose: public header for CMP connection management.

Important symbols/configuration: `enum cmp_direction`, `struct cmp_connection`, and reserve/establish/break API. Dependencies/integration: shared contract for drivers that manage FireWire point-to-point streams. Study note: the structure stores both resource allocation state and last PCR state, so callers should treat it as stateful, not stateless helper context.
