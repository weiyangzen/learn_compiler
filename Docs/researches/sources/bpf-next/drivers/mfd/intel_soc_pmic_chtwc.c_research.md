# Research: sources/bpf-next/drivers/mfd/intel_soc_pmic_chtwc.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_chtwc.c`
Purpose: Cherry Trail Whiskey Cove PMIC core over multi-address I2C, with DMI-based model tagging and top-level IRQ fanout to child devices.  
Important symbols/configuration: custom 16-bit regmap format where upper byte encodes I2C slave address, `_HRV` check for `CHT_WC_HRV`, DMI model table filling `pmic->cht_wc_model`, and child cells for power-source, external charger, region, and LEDs.  
Dependencies/integration: uses `i2c_smbus_*`, `regmap_irq`, ACPI `INT34D3`, and built-in registration via `builtin_i2c_driver`.  
Risks/study notes: address-swizzling by temporarily overwriting `client->addr` is delicate but localized; model-specific behavior is deferred to child drivers via `cht_wc_model`.
