# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hti.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hti.h`
Purpose: small interface for HTI state init/query. Important API: init, PHY-use query, DPLL mask query. Integration role: allows other display code to consult HTI ownership without peering into `display->hti.state`. Study note: no fallback behavior is defined here; callers must interpret zero as “no HTI reservation”.
