# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_preempt.c

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_preempt.c`
- Purpose: generic A6xx/A7xx-style ring preemption implementation, including watchdog, state transitions, per-ring save/restore records, and trigger/IRQ handling.
- Important symbols:
  - `a6xx_preempt_timer`: 10-second watchdog that marks preemption faulted and queues recovery.
  - `preempt_prepare_postamble` / `preempt_disable_postamble`: modifies a GPU-side command buffer used after context switch, tied to perf counter SRAM init.
  - `a6xx_preempt_irq`, `a6xx_preempt_trigger`, `a6xx_preempt_hw_init`: core preemption state machine.
  - `preempt_init_ring`, `a6xx_preempt_init`, `a6xx_preempt_fini`: BO allocation and lifecycle for preemption records and SMMU info.
- Dependencies: helpers from `a6xx_preempt.h`, GEM kernel BO allocation, MMU pagetable parameter query, tracepoints, GMU keepalive register access, recovery worker.
- Integration role: this is the scheduler-facing mechanism that lets multiple ringbuffers time-slice safely, update WPTR at the right time, and recover when CP context switching stalls.
- Risks:
  - `a6xx_preempt_fini()` only frees `preempt_bo[]` in this excerpt; the separately allocated `preempt_smmu_bo[]` and postamble BO are not released here.
  - `preempt_init_ring()` can return after the second BO allocation fails without cleaning up the first BO for that ring.
  - The logic is concurrency-heavy: state atomics, `eval_lock`, per-ring `preempt_lock`, and `restore_wptr` must remain consistent.
- Study notes: read this together with `a6xx_preempt.h`. The key design is “pick next ring, snapshot its SMMU/wptr state, arm watchdog, flip CP context-switch control, finish in IRQ, then retrigger if more work exists.”
