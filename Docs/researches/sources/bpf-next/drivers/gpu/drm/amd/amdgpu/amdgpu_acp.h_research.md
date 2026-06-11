# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.h

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.h`
Purpose: internal ACP state container and exported IP-block declaration.

Important symbols:
- `struct amdgpu_acp` holds:
  - `parent`
  - `cgs_device`
  - `private`
  - `acp_cell`
  - `acp_res`
  - `acp_genpd`
- `extern const struct amdgpu_ip_block_version acp_ip_block`

Dependencies/integration:
- Included by `amdgpu.h`; `struct amdgpu_device` embeds `struct amdgpu_acp` when `CONFIG_DRM_AMD_ACP` is enabled.
- Pairs directly with `amdgpu_acp.c`.

Risks:
- `struct acp_pm_domain` is opaque here and defined in the C file, so consumers cannot inspect PM-domain internals.
- Ownership/lifetime of `acp_cell` and `acp_res` is manual.

Study notes:
- Minimal header; the real behavior lives entirely in `amdgpu_acp.c`.
