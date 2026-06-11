# Research: sources/bpf-next/drivers/mfd/intel_soc_pmic_mrfld.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_mrfld.c`
Purpose: Basin Cove PMIC IPC-based MFD driver where firmware already demultiplexes level-1 PMIC interrupts into separate platform IRQs.  
Important symbols/configuration: IPC-backed regmap read/write helpers, mutable `irq_level2_resources[]`, and fixed child set `bcove_dev[]` for power, thermal, BCU, ADC, charger, power-source, GPIO, and region.  
Dependencies/integration: depends on SCU IPC accessors, ACPI `INTC100E`, and platform-provided IRQ list.  
Risks/study notes: IRQ resources are global mutable storage, filled per probe; like similar old MFD drivers, this design assumes uncomplicated instancing.
