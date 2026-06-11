# Research: sources/bpf-next/drivers/mfd/hi655x-pmic.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/hi655x-pmic.c`
- Purpose: platform/MMIO MFD core for HiSilicon HI655x PMICs with regmap IRQ support.
- Important symbols/config: `hi655x_irq_chip` exposes eight IRQ bits from one status/mask register; `hi655x_pmic_devs[]` adds powerkey, regulator, and clock children; version register is validated against `PMU_VER_START..PMU_VER_END`.
- Dependencies/integration: probe maps MMIO, creates regmap, clears local IRQ state, acquires optional `"pmic"` GPIO, converts it to an IRQ for `regmap_add_irq_chip()`, and passes the regmap IRQ domain to `mfd_add_devices()`.
- Risks: GPIO is acquired with `devm_gpiod_get_optional()`, but `gpiod_to_irq(pmic->gpio)` is used unconditionally later, so a missing GPIO path looks unsafe; local IRQ clear happens before parent IRQ chip installation, which assumes hardware tolerates blind clearing.
- Study notes: this file couples version gating with IRQ domain setup; the powerkey child receives three named IRQ resources (`down`, `up`, `hold 4s`).
