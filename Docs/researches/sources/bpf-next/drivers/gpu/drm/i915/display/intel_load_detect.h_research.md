# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_load_detect.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_load_detect.h`
Purpose: declarations for temporary pipe acquisition/release during load detect. Integration role: used by connector detect code that needs a transient active pipe. Study note: returned state is for restoration, not for later arbitrary reuse.
