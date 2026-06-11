# Research: sources/bpf-next/include/linux/mfd/max77843-private.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/max77843-private.h`
- Purpose: private register/bitfield map for the MAX77843 MFD, covering topsys, haptic, LED, charger, fuel-gauge, MUIC, and shared interrupt routing.
- Important symbols: per-function I2C slave addresses (`I2C_ADDR_*`), register enums (`max77843_*_reg`), logical IRQ enums (`max77843_irq`, `max77843_irq_muic`), and many masks/shifts for charger current limits, MUIC cable detection, switch routing, and SAFEOUT control.
- Dependencies/integration: includes `linux/i2c.h` and `linux/regmap.h`; meant for internal drivers that use regmap/I2C to decode status and program sub-blocks of one PMIC.
- Risks: heavy macro usage with encoded values and shifts makes misuse easy; register semantics are split across many unrelated blocks in one header; consumers must distinguish logical IRQ enum values from raw register bit masks.
- Study notes: treat it as the canonical ABI between MAX77843 subdrivers and the chip register layout, especially for charger current scaling and MUIC path-switch programming.
