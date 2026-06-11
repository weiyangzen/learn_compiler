# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/arct_reg_init.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/arct_reg_init.c`
- Initializes `adev->reg_offset[hwip][instance]` for Arcturus-family hardware using generated base tables from `arct_ip_offset.h`.
- The single exported routine, `arct_reg_base_init()`, fills offsets for GC, HDP, MMHUB, ATHUB, NBIO, MP0/1, UVD, DF, OSSSYS, SDMA0-7, SMUIO, THM, UMC, and RSMU across `MAX_INSTANCE`.
- Integration role: low-level prerequisite for later `SOC15` register accessor macros to resolve per-IP base offsets. Study note: the comment explicitly says only driver-needed IP blocks are initialized, so missing blocks are intentional rather than accidental.
