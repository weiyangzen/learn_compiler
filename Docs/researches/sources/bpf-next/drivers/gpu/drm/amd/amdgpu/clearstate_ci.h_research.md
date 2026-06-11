# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_ci.h

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_ci.h`
- Purpose: static clear-state/default-register tables for CI-class context state, represented as register extents grouped by section.
- Important symbols/configuration: `ci_SECT_CONTEXT_def_1` through `_7` contain default values and holes for contiguous register spans; `ci_SECT_CONTEXT_defs` maps each array to a base register index and count; `ci_cs_data` tags the whole set as `SECT_CONTEXT`.
- Dependencies: relies on `struct cs_extent_def` and `struct cs_section_def` from `clearstate_defs.h`; consumed by code that uploads or validates clear-state/context defaults.
- Integration role: data-only ABI artifact describing the initial graphics context image for CI hardware.
- Risks: because this is dense positional data, off-by-one edits or register-map drift are hard to review and can silently corrupt GPU context programming. “HOLE” placeholders matter for indexing continuity.
- Study notes: do not read as executable logic. Instead, view it as a serialized register-default table keyed by base register plus extent length.
