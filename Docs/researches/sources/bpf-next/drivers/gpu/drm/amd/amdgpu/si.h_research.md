# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si.h

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si.h`
Purpose: tiny SI-family public header.  
Important symbols/configuration: `SI_FLUSH_GPU_TLB_NUM_WREG`, `si_srbm_select()`, `si_set_ip_blocks()`.  
Dependencies/integration role: included by SI implementation files to share the TLB-flush write count and top-level IP-block assembly prototype.  
Risks/study notes: minimal surface; real behavior lives elsewhere, so this file is mainly useful for tracking cross-file entry points.
