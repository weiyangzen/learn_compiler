# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_connector.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_connector.h`
- Purpose: shared connector helper declarations.
- Important symbols/configuration: lifecycle helpers, mode/EDID helpers, common property attachers, and retry-work control.
- Dependencies/integration: included by concrete connector implementations and common display code.
- Risks/study notes: this is the stable interface for connector drivers; the breadth of helpers shows Intel keeps generic connector behavior centralized rather than duplicating it per output type.
