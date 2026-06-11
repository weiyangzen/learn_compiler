# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_uc_types.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_uc_types.h`
- Purpose: aggregate type for all Xe microcontroller subsystems.
- Important symbols: `struct xe_uc` bundling `xe_guc`, `xe_huc`, `xe_gsc`, and `xe_wopcm`.
- Dependencies/integration: enables `xe_uc.c` and callers to treat UC state as one GT-owned object while still delegating to subsystem-specific code.
- Risks/study notes: intentionally only a composition header; ownership/lifetime rules live in the per-subsystem implementations.
