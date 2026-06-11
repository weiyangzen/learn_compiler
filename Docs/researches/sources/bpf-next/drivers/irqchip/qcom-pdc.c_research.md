# Research: sources/bpf-next/drivers/irqchip/qcom-pdc.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/qcom-pdc.c`
Purpose: Qualcomm PDC hierarchical wakeup interrupt controller that sits between GPIO wake sources and a parent GIC, with polarity conversion and version/SoC quirks. Important symbols are `struct pdc_pin_region`, register access helpers, `qcom_pdc_gic_set_type()`, `pdc_setup_pin_mapping()` using `qcom,pdc-ranges`, and the X1E `IRQ_ENABLE_BANK` write remap workaround. Dependencies are DT hierarchy, parent GIC domain, direct MMIO, Qualcomm GPIO no-wake semantics (`GPIO_NO_WAKE_IRQ`), and wakeup bus token support. Integration role: alloc translates a local pin to a parent hwirq through region tables, normalizes both-edge/low triggers into rising/high for the GIC, and exposes parent-backed wake-capable IRQs. Risks/study notes: PDC register layout changes at version 3.2; trigger-type changes explicitly clear phantom pending state; X1E workaround depends on mapping a “previous DRV region” not described as a normal resource.
