# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.h

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.h`
- Purpose: small interface/header for the virtual KMS block.
- Important symbols/config: default/preferred resolution macros `XRES_DEF/YRES_DEF`, hard mode limits `XRES_MAX/YRES_MAX`, `drm_crtc_to_amdgpu_vkms_output()` container helper, exported `amdgpu_vkms_ip_block`.
- Dependencies: depends on `struct amdgpu_crtc`, DRM connector/encoder types, and `ktime_t`.
- Integration role: `struct amdgpu_vkms_output` bundles the per-output objects used by `amdgpu_vkms.c`: `amdgpu_crtc`, `drm_encoder`, `drm_connector`, plus `period_ns`.
- Risks: `event` field exists in the struct but visible code sends events through `crtc->state->event`; this field appears unused in this subset and is worth checking for dead-state or future coupling.
- Study notes: treat this as the object model for one virtual display pipeline instance per CRTC.
