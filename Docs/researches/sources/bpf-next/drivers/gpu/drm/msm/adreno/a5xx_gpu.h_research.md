# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_gpu.h

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_gpu.h`
- **Purpose:** Defines the A5xx family wrapper, preemption record ABI, helper APIs, and preemption state machine.
- **Important symbols/config:** `struct a5xx_gpu` adds firmware BO/iova fields, GPMU state, current/next ring, per-ring preemption buffers, `last_seqno`, shadow RPTR buffer, and `has_whereami`; `enum preempt_state` documents the lockless state machine; `struct a5xx_preempt_record` is the CPU/CP shared context-switch record; helpers include `shadowptr()`, `spin_usecs()`, `a5xx_in_preempt()`.
- **Dependencies/integration:** Shared by `a5xx_gpu.c`, `a5xx_power.c`, and `a5xx_preempt.c`; structure layout is effectively ABI with the CP microcode.
- **Risks/study notes:** Preemption record constants (`A5XX_PREEMPT_RECORD_MAGIC`, 64 KiB record size, counter append area) are hardware/microcode contracts, not arbitrary driver choices; mistakes here would corrupt context switching rather than cause simple software failures.
