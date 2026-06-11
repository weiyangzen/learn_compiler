# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v14_0_2.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v14_0_2.c`
Purpose: SMUIO v14.0.2 helpers for ROM offsets and a 64-bit GPU clock counter reader.  
Important symbols/configuration: `smuio_v14_0_2_get_gpu_clock_counter()` reads upper/lower TSC-style registers under `preempt_disable()` and retries lower if upper changed mid-read; exported in `smuio_v14_0_2_funcs`.  
Dependencies/integration role: gives common code a stable way to sample a monotonically increasing hardware counter and access ROM registers for v14 hardware.  
Risks/study notes: correctness depends on the double-read pattern around split 64-bit registers; this is a standard hardware-counter race mitigation worth comparing against newer versions.
