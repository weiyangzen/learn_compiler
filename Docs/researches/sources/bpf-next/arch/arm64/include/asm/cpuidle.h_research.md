# Research: sources/bpf-next/arch/arm64/include/asm/cpuidle.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cpuidle.h`
Purpose: cpuidle IRQ-context save/restore helpers, especially for pseudo-NMI systems using priority masking. Key symbols: `struct arm_cpuidle_irq_context`, `arm_cpuidle_save_irq_context`, `arm_cpuidle_restore_irq_context`. Depends on `CONFIG_ARM64_PSEUDO_NMI`, GIC PMR accessors, and `system_uses_irq_prio_masking()`; integrates around idle-state entry/exit. Risks/study: on non-pseudo-NMI builds the helpers collapse to no-ops, so callers must not assume saved state is populated.
