# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v1_0.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v1_0.c`
- Implements ATHUB clock-gating control for older IP versions by toggling `mmATHUB_MISC_CNTL` bits for medium-grain clock gating and light sleep.
- Core routines are `athub_v1_0_set_clockgating()` and `athub_v1_0_get_clockgating()`, with helpers `athub_update_medium_grain_clock_gating()` and `athub_update_medium_grain_light_sleep()`. Dependencies are `soc15` register macros, generated ATHUB masks/offsets, and `adev->cg_flags`.
- Integration role: versioned ATHUB backend chosen by IP version. Risk/study note: `get_clockgating()` ORs into `*flags` instead of initializing it, so callers must zero the output first.
