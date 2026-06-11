# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_0.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_0.h`
Purpose: header for the v6.0 init-only UMC backend.

Important symbols/configuration: only exports `extern const struct amdgpu_umc_funcs umc_v6_0_funcs`.

Dependencies/integration: includes `soc15_common.h` and `amdgpu.h` so the core driver can bind this function table.

Risks: none beyond version selection; the header is only an interface declaration.

Study notes: this is the simplest UMC header in the set and helps delimit which functionality existed in v6.0 versus later RAS-capable versions.
