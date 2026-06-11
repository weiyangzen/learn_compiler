# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.h`
Purpose: declaration header exposing the SDMA v2.4 IP block descriptor.

Important symbols/configuration: `extern const struct amdgpu_ip_block_version sdma_v2_4_ip_block;`.

Dependencies/integration: this is the link point used by IP-discovery/registration code to attach the SDMA backend.

Risks/study notes: no policy here; all behavior is in `sdma_v2_4.c`.
