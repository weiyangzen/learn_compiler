# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_0.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_0.c`
Purpose: SMUIO v15.0.0 helper exposing only GPU clock-counter sampling.  
Important symbols/configuration: `smuio_v15_0_0_get_gpu_clock_counter()` mirrors the v14 split-register read algorithm and is the sole member of `smuio_v15_0_0_funcs`.  
Dependencies/integration role: indicates that for this IP revision, higher layers may rely only on the counter service from SMUIO.  
Risks/study notes: notably no ROM-offset helpers here, so the function table is intentionally narrow.
