# Research: sources/bpf-next/drivers/mfd/intel_soc_pmic_crc.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_crc.c`
Purpose: Crystal Cove PMIC MFD driver with BYT/CHT platform split, IRQ setup, PWM lookup publication, and child-device registration.  
Important symbols/configuration: `crystal_cove_config_*` selects cell arrays for Bay Trail vs Cherry Trail, single-level `crystal_cove_irq_chip`, and `crc_pwm_lookup` exports a PWM consumer binding for Intel graphics.  
Dependencies/integration: standard I2C regmap/IRQ flow, platform detection via `soc_intel_is_byt()`, and MFD children for pwrsrc/thermal/BCU/ADC/charger/GPIO/PMIC/PWM depending on platform.  
Risks/study notes: platform split is runtime, not ID-based; IRQ domain bus token is explicitly changed to `DOMAIN_BUS_NEXUS` to avoid clashes with child irqchips.
