# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_survivability_mode.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_survivability_mode.h`
- Purpose: Public survivability mode control/query interface.
- Important symbols/config: Declares boot enable, runtime enable, boot-enabled query, and request detection helpers.
- Dependencies/integration/risk/study: Used by probe/runtime error handling paths. Read with the `.c` file to see platform restrictions and mode semantics.
