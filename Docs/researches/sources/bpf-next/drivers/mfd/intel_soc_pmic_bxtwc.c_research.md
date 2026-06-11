# Research: sources/bpf-next/drivers/mfd/intel_soc_pmic_bxtwc.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_bxtwc.c`
Purpose: core MFD/IRQ driver for Broxton Whiskey Cove PMIC reached through SCU IPC rather than native I2C.  
Important symbols/configuration: custom regmap byte read/write over IPC, many `regmap_irq_chip` layers for level-1 and chained level-2 domains, admin-only sysfs raw register access (`addr`/`val`), ACPI `_HRV` validation, and child cell groups for thermal/GPIO/region plus TMU/BCU/ADC/charger branches.  
Dependencies/integration: relies on `intel_scu_ipc_dev_*`, `regmap_irq`, shared `struct intel_soc_pmic`, and ACPI ID `INT34D3`.  
Risks/study notes: interrupt topology is the hard part here; there is also an explicit charger-mask hardware workaround, so charger behavior may depend on this driver writing PMIC state correctly.
