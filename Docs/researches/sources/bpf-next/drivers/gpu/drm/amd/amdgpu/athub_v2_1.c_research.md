# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_1.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_1.c`
- Implements ATHUB clock-gating for IP versions 2.1.x and 2.4.0 using the same `ATHUB_MISC_CNTL` gate/LS bits as earlier variants.
- Important functions are `athub_v2_1_set_clockgating()` and `athub_v2_1_get_clockgating()`, plus the local update helpers. It depends on generated v2.1 offsets/masks and `adev->cg_flags`.
- Integration role: another narrow per-generation backend. Study note: behavior is nearly identical to v1.0, so the main thing to study is the supported IP-version matrix rather than algorithmic differences.
