# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_preempt.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_preempt.c`
- **Purpose:** Implements A5xx multi-ring preemption: ring selection, state transitions, timer-based timeout detection, hardware restore-address programming, IRQ completion, and preemption-record allocation.
- **Important symbols/config:** `try_preempt_state()` / `set_preempt_state()` manage the atomic state machine; `get_next_ring()` picks the highest-priority non-empty ring; `a5xx_preempt_trigger()` arms hardware preemption and watchdog timer; `a5xx_preempt_irq()` finalizes ring switch; `preempt_init_ring()` allocates per-ring preemption and counter buffers and seeds `a5xx_preempt_record`.
- **Dependencies/integration:** Tightly coupled to `a5xx_gpu` fields, `get_rptr()` semantics, shadow RPTR support, ring `preempt_lock`, and the CP context-switch registers programmed in `a5xx_gpu.c`.
- **Risks/study notes:** Any preemption-init failure silently degrades to `nr_rings = 1`; ring priority is fixed by ring-array order; the code is deliberately lock-minimal, so correctness depends on the documented state transitions and memory barriers.
