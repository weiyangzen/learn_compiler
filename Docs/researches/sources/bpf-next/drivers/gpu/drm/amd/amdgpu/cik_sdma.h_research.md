# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_sdma.h

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_sdma.h`
- Purpose: header exposing the CIK SDMA IP block descriptor.
- Important symbols/configuration: `extern const struct amdgpu_ip_block_version cik_sdma_ip_block;`.
- Dependencies: used by `cik_set_ip_blocks`.
- Integration role: registration hook for the CIK DMA subsystem.
- Risks: none in the header itself.
- Study notes: the substantive API is embedded in `cik_sdma.c` via function tables rather than separate prototypes.
