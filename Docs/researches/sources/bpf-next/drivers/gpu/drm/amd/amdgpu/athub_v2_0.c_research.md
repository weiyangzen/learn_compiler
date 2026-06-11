# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_0.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_0.c`
- Same functional area as v1.0, but tuned for ATHUB IP v1.3.1/2.0.x and with slightly stricter early exits when capability flags are absent.
- Key routines are `athub_v2_0_update_medium_grain_clock_gating()`, `athub_v2_0_update_medium_grain_light_sleep()`, `athub_v2_0_set_clockgating()`, and `athub_v2_0_get_clockgating()`. Dependencies are the v2.0 generated register headers and SOC15 accessors.
- Integration role: per-IP specialization for ATHUB power gating. Study note: unlike v1.0, helpers return immediately if the relevant capability flag is not enabled, reducing unnecessary register traffic.
