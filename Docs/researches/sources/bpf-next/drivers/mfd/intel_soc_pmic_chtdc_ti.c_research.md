# Research: sources/bpf-next/drivers/mfd/intel_soc_pmic_chtdc_ti.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_chtdc_ti.c`
Purpose: I2C/regmap-based MFD driver for the Dollar Cove TI PMIC used on Cherry Trail designs.  
Important symbols/configuration: one-level IRQ map in `chtdc_ti_irq_chip`, fixed child set for power button/ADC/thermal/power source/battery/region, and a simple `regmap_config` with single-register reads only.  
Dependencies/integration: standard `i2c`, `regmap`, `regmap_irq`, and `devm_mfd_add_devices()` flow; ACPI HID is `INT33F5`.  
Risks/study notes: minimal policy in this file, so correctness mostly depends on child drivers matching the IRQ/resource numbering.
