# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_dma.h

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_dma.h`
Purpose: public declaration header for the SI SDMA IP block.  
Important symbols/configuration: `extern const struct amdgpu_ip_block_version si_dma_ip_block;`.  
Dependencies/integration role: lets `si.c` and other assembly points reference the SDMA IP block descriptor.  
Risks/study notes: no behavior here; any compatibility issue would come from mismatched IP-block expectations in callers.
