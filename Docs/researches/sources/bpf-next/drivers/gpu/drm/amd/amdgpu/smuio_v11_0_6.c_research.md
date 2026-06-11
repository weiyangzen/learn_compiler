# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0_6.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0_6.c`
Purpose: same general SMUIO service layer as v11.0, but against v11.0.6 register definitions.  
Important symbols/configuration: same ROM index/data offset helpers and clock-gating state helpers, exported as `smuio_v11_0_6_funcs`.  
Dependencies/integration role: per-IP-version specialization using `smuio_11_0_6_*` headers.  
Risks/study notes: behavior is nearly identical to v11.0, so version drift is mainly in register header selection rather than algorithm changes.
