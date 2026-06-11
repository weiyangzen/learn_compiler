# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_gpu.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_gpu.c`
- **Purpose:** Core A5xx implementation covering submission, lockless/preemptive ring scheduling, firmware BO loading, zap shader boot, hardware init, power/resume helpers, crashdump/state capture, fault handling, and lifecycle.
- **Important symbols/config:** `a5xx_submit()` emits preemption/protected-mode setup, 64-bit IB packets, fence writeback, and `CP_CONTEXT_SWITCH_YIELD`; `a5xx_flush()` optionally injects `CP_WHERE_AM_I` and updates live `WPTR`; `a5xx_hw_init()` is the main register programming path for VBIF, UCHE, CP protect, 64-bit address mode, quirks, HWCG, preemption, GPMU, and secure-mode exit; `a5xx_gpu_state_get_hlsq_regs()` uses the CP crashdumper to scrape HLSQ/SP/TP aperture registers that CPUs cannot normally read.
- **Dependencies/integration:** Depends on `a5xx_preempt.*`, `a5xx_power.c`, `msm_gem` BO helpers, SMMU fault hooks, QCOM SCM zap-shader control, OPP/NVMEM speed-bin logic, firmware blobs, and the generic adreno recovery/state framework.
- **Risks/study notes:** `a5xx_submit_in_rb()` reuses loop variable `i` for both command iteration and dword copy, which is easy to misread and is brittle; preemption is automatically disabled if microcode lacks `WHERE_AM_I`; interrupt handling is much richer than older generations and is the main place to study real fault surfaces (`RBBM`, `CP`, `UCHE`, hang-detect, GPMU).
