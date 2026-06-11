# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.h

Source group: `group-001339-ef7951862fcf`
Grouped report: `Docs/researches/groups/group-001339-ef7951862fcf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.h`
- Purpose: minimal public header for the GFX12 IP block implementation.
- Important symbols: `extern const struct amdgpu_ip_block_version gfx_v12_0_ip_block;` and `int gfx_v12_0_request_gfx_index_mutex(struct amdgpu_device *adev, bool req);`.
- Dependencies: relies on prior visibility of `struct amdgpu_device` and `struct amdgpu_ip_block_version`; it does not include those definitions itself.
- Integration role: gives other AMDGPU code a way to reference/register this IP block and call a GFX-index mutex helper implemented elsewhere.
- Risks/study notes: intentionally thin and order-dependent. The visible `.c` file defines `gfx_v12_0_ip_block`, but the mutex helper implementation is not shown here, so its behavior cannot be inferred from this subset alone. Also, the copyright line contains a visible typo (`dvanced`).
