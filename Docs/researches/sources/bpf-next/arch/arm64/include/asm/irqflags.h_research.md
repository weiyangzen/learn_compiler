# Research: sources/bpf-next/arch/arm64/include/asm/irqflags.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/irqflags.h`
Purpose: local IRQ enable/disable/save/restore for both DAIF-based and PMR-based masking. Key symbols: `arch_local_irq_enable/disable/save_flags/restore`, `arch_irqs_disabled*`, internal `__daif_*` and `__pmr_*` helpers. Depends on barriers, sysregs, GIC PMR state, and `system_uses_irq_prio_masking()`; integrates with generic `local_irq_*` APIs. Risks/study: saved “flags” mean different things in DAIF vs PMR mode, so code must use arch helpers consistently rather than interpret raw values generically.
