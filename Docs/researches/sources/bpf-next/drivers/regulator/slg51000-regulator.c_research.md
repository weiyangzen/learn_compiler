# Research: sources/bpf-next/drivers/regulator/slg51000-regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/slg51000-regulator.c`
- Purpose: Dialog/Renesas SLG51000 multi-LDO I2C regulator driver with dynamic per-LDO voltage range discovery and IRQ-based fault notification.
- Key symbols/config: `slg51000` owns regmap, per-rail descriptors/devices, optional chip-select GPIO, and IRQ; access tables in `slg51000_regmap_config` tightly constrain readable/writeable/volatile registers; `slg51000_regulator_init()` reads `MINV/MAXV` metadata and mode bits to specialize each descriptor, including converting LDO5/6 into switch-only regulators when bypass mode is fused/configured.
- Dependencies/integration/risk notes: depends on companion header constants, `i2c`, `regmap`, regulator core, GPIO, and threaded IRQ handling; integration includes `slg51000_irq_handler()` issuing over-current and over-temp notifier events and `slg51000_clear_fault_log()` reading persistent fault flags; key risks are heavy dependence on device-programmed register metadata, silent descriptor mutation from static `regls_desc`, and IRQ logic that treats status/mask layouts as fixed across LDO blocks.
