# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-pe.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-pe.c`
- Purpose: pixel-engine master component and runtime init point for PE-owned subblocks.
- Important symbols: `dc_pe_bind()`, `dc_pe_post_bind()`, `dc_pe_runtime_resume()`, runtime suspend/resume callbacks.
- Dependencies: PM runtime, AXI clock, child-component pointers from `dc_drm_device`, init functions from CF/ED/LB/FU blocks.
- Integration role: centralizes PE clocking and block reinitialization after power-up, then exposes grouped pointers to the rest of the driver.
- Risks: runtime-resume blindly iterates arrays and dereferences each pointer, so post-bind completeness matters.
- Study notes: this driver does not directly parse MMIO resources; it mostly manages clock/power and object wiring.
