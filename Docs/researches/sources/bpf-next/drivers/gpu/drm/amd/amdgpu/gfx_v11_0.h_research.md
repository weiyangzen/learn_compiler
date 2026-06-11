# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.h

Source group: `group-001338-54e8422d92cb`
Grouped report: `Docs/researches/groups/group-001338-54e8422d92cb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.h`
Purpose: public header for the GFX11 AMDGPU block plus one mutex helper declaration.

Important symbols/configuration:
- `extern const struct amdgpu_ip_block_version gfx_v11_0_ip_block;`
- `int gfx_v11_0_request_gfx_index_mutex(struct amdgpu_device *adev, bool req);`

Dependencies:
- Requires `struct amdgpu_device` and `struct amdgpu_ip_block_version` declarations from includers; this header does not include them directly.

Integration role:
- Used by other GFX11-adjacent units, including the GFX11.0.3 RAS specialization file in this prompt.

Risks:
- Same include-order fragility as the GFX10 header.
- Copyright banner again has the `dvanced` typo.

Study notes:
- The only non-extern API exposed here is the GFX index mutex helper, which matches the reset logic implemented in `gfx_v11_0.c`.
