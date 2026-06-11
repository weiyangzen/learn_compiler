# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rpm.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rpm.c`
- Purpose: thin adapter layer from display code to the parent runtime-PM interface stored under `display->parent->rpm`.
- Important details: it exposes normal/raw/noresume/if-in-use wakeref getters plus put and assertion helpers, keeping display code decoupled from the concrete parent implementation. Risks/study notes: there is no local validation or fallback here, so pairing and lifetime rules come entirely from the upstream RPM backend.
