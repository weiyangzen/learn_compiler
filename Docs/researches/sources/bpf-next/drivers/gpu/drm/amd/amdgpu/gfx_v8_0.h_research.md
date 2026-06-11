# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.h

Source group: `group-001343-69e7fb55bffc`
Grouped report: `Docs/researches/groups/group-001343-69e7fb55bffc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.h`

Purpose: minimal public header for the GFX8 implementation. It exposes the IP block descriptors and one MQD programming helper needed outside the `.c` unit.

Important symbols/configuration:
- `extern const struct amdgpu_ip_block_version gfx_v8_0_ip_block;`
- `extern const struct amdgpu_ip_block_version gfx_v8_1_ip_block;`
- `int gfx_v8_0_mqd_commit(struct amdgpu_device *adev, struct vi_mqd *mqd);`

Dependencies and integration role:
- Forward-declares `struct amdgpu_device` and `struct vi_mqd` to avoid pulling larger headers into dependents.
- Serves as the link boundary for other AMDGPU code that needs to register/use the GFX8/GFX8.1 IP block or commit a prepared MQD.

Risks and study notes:
- The header intentionally exposes very little; most implementation details remain private in `gfx_v8_0.c`.
- `gfx_v8_0_mqd_commit()` is the only non-static programming primitive exported here, which suggests external code may prepare MQDs but relies on this file for final register programming semantics.
