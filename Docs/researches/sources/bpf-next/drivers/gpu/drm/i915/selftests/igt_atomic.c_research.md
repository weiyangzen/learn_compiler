# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_atomic.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_atomic.c`
Purpose: defines standard atomic-context phases used by tests that need to run code with preemption, softirqs, or hard IRQs disabled.

Important symbols/configuration: private begin/end pairs wrap `preempt_disable`, `local_bh_disable`, and `local_irq_disable`; exported table is `igt_atomic_phases[]`.

Dependencies/integration: paired with `igt_atomic.h`; intended as reusable test scaffolding.

Risks: misuse can extend critical sections too long in selftests.

Study notes: tiny utility, but it standardizes “run this in progressively harsher atomic contexts”.
