# Research: sources/bpf-next/drivers/mfd/rohm-bd718x7.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rohm-bd718x7.c`
- Purpose: Small MFD parent for BD71837/BD71847/BD71850 PMICs, exposing clock, PMIC, and power-key children.
- Important symbols/config:
  - `bd71837_mfd_cells` and `bd71847_mfd_cells` wire up `gpio-keys`, `*-clk`, and `*-pmic`.
  - `bd718xx_irq_chip` exposes a single IRQ register (`BD718XX_REG_IRQ`) with 7 power/reset/watchdog related interrupts.
  - `bd718xx_init_press_duration()` programs `rohm,short-press-ms` and `rohm,long-press-ms` into `PWRONCONFIG` registers.
- Dependencies/integration:
  - Uses `devm_regmap_init_i2c`, `devm_regmap_add_irq_chip`, and `devm_mfd_add_devices`.
  - DT compatible selects chip variant; `rohm,bd71850` is treated like BD71847 here.
  - `gpio-keys` child gets its IRQ via `regmap_irq_get_virq(BD718XX_INT_PWRBTN_S)`.
- Risks:
  - Shared static `button` and `bd718xx_powerkey_data` are mutable global state.
  - Duration programming silently skips a property if it is absent; only write failures are logged.
- Study notes: Probe flow is linear and compact; most hardware detail lives in `linux/mfd/rohm-bd718x7.h`.
