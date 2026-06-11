# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v12_0.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v12_0.h`
Purpose: declarations and hardware constants for the UMC v12.0 backend.

Important symbols/configuration: register spacing constants (`UMC_V12_0_NODE_DIST`, `UMC_V12_0_INST_DIST`, `UMC_V12_0_CROSS_NODE_OFFSET`), CE counter thresholds/init values, channel/instance counts, bad-page fanout constants, physical-address bit positions (`UMC_V12_0_PA_*`), MCA row base bit, MCA hardware identity constants, and MCA IPID decoding macros (`MCA_IPID_2_*`).

Dependencies/integration: includes `soc15_common.h` and `amdgpu.h`; exports classifier prototypes and `extern struct amdgpu_umc_ras umc_v12_0_ras` for the core driver.

Risks: these constants are the contract the `.c` file relies on for decoding addresses and register topology. Any mismatch with silicon layout or generated register headers would silently skew RAS accounting.

Study notes: the most important parts are the PA bit positions and IPID decode macros, because those drive deferred error address reconstruction and source identification.
