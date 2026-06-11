# Research: sources/bpf-next/include/linux/irqchip/arm-gic-v3-prio.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-gic-v3-prio.h`
Purpose: defines PMR/RPR-visible priority levels for GICv3 regular IRQs, pseudo-NMIs, and fully unmasked state. Important symbols: `GICV3_PRIO_UNMASKED`, `GICV3_PRIO_IRQ`, `GICV3_PRIO_NMI`, `GICV3_PRIO_PSR_I_SET`, conversion helpers between priority and non-secure view, and `static_assert`s validating ordering/round-tripping. Dependencies: only basic C/assembler split. Risks/study notes: the assertions are the key safeguard; priority constants are architecture-sensitive and used in code that mixes priority masking with `PSR.I`.
