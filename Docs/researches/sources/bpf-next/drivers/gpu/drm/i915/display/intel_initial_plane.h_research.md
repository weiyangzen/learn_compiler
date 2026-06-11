# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_initial_plane.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_initial_plane.h`
Purpose: declarations for initial-plane import and vblank wait helpers. Integration role: called during display init and from platform code that needs the generic import sequence. Study note: interface is intentionally narrow because most hardware-specific work is delegated through the parent interface.
