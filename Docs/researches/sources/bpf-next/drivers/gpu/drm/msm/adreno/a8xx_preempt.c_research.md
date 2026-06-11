# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a8xx_preempt.c

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a8xx_preempt.c`
- Purpose: A8xx-specific preemption trigger/IRQ path using A8xx register definitions while reusing the generic preemption model.
- Important symbols:
  - `preempt_prepare_postamble` / `preempt_disable_postamble`: same idea as A6xx, but targeting `REG_A8XX_RBBM_PERFCTR_*`.
  - `a8xx_preempt_keepalive_vote`, `a8xx_preempt_irq`, `a8xx_preempt_hw_init`, `a8xx_preempt_trigger`.
- Dependencies: `a6xx_preempt.h` helpers, GMU register writes, tracepoints, A8xx context-switch register macros, `struct a7xx_cp_smmu_info`.
- Integration role: paired with `a8xx_gpu.c`; it is the generation-specific IRQ/trigger half, while allocation/lifecycle still comes from the generic preemption code path elsewhere.
- Risks:
  - This is near-duplicate logic of `a6xx_preempt.c`; divergence between the two copies is a maintenance hazard.
  - It assumes the generic BO/init helpers remain layout-compatible with A8xx register expectations.
- Study notes: diff this file against `a6xx_preempt.c` to isolate exactly what changed for A8xx: mostly register addresses and keepalive register names, not the state machine itself.
