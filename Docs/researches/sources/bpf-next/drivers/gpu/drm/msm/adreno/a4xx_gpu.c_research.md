# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_gpu.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_gpu.c`
- **Purpose:** Implements A4xx submission, clock-gating programming, hardware init, PM hooks, recovery, IRQ handling, timestamp/busy sampling, and GPU init.
- **Important symbols/config:** `a4xx_submit()` uses `CP_INDIRECT_BUFFER_PFE`; `a4xx_enable_hwcg()` programs a large family/revision-specific HW clock-gating matrix; `a4xx_hw_init()` sets VBIF, UCHE trap base, CP protection, GMEM base, microcode, and interrupts; `a4xx_pm_suspend()/resume()` add A430-specific power-domain handling; `a4xx_gpu_funcs` exposes timestamp support.
- **Dependencies/integration:** Uses generic adreno bring-up plus OCMEM allocation, ICC bandwidth APIs, XML registers, and `adreno_is_a405/a420/a430` feature branching.
- **Risks/study notes:** A430 PM resume spins until a power bit appears with no explicit timeout in the visible loop; clock-gating and ECO programming are revision-sensitive; optional OCMEM interconnect path is treated as nullable, so correctness depends on the ICC API handling that case.
