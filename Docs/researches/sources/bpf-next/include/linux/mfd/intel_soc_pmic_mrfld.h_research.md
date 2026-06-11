# Research: sources/bpf-next/include/linux/mfd/intel_soc_pmic_mrfld.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/intel_soc_pmic_mrfld.h`
Purpose: Basin Cove / Merrifield PMIC register and interrupt definitions. Important symbols: ID register masks and extraction macros (`BCOVE_MINOR/MAJOR/VENDOR`), level-1 and level-2 IRQ register addresses, interrupt bit definitions for power button, ADC, charger, and critical blocks, and secondary charger IRQ registers. Dependencies/integration: child drivers use this with the generic Intel SoC PMIC parent to interpret raw IRQ/status bits. Risks/study notes: this header is intentionally narrow and interrupt-centric; it does not expose parent state. Bit definitions are split between level-1 router bits and block-local level-2 bits, so IRQ setup must map both layers correctly.
