# Research: sources/bpf-next/drivers/mfd/rohm-bd71828.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rohm-bd71828.c`
- Purpose: MFD parent for ROHM BD71815, BD71828, and BD72720 PMICs. It builds regmaps, IRQ domains, and child devices (`pmic`, `rtc`, `power`, `clk`, `gpio`, `led`, `gpio-keys`).
- Important symbols/config:
  - `bd71815_mfd_cells`, `bd71828_mfd_cells`, `bd72720_mfd_cells` describe child topology and per-child IRQ resources.
  - `bd71815_regmap`, `bd71828_regmap`, `bd72720_regmap_4b/_4c`, and `bd72720_wrapper_map_config` define cache/volatile behavior and the BD72720 dual-slave abstraction.
  - `bd71815_irq_chip`, `bd71828_irq_chip`, `bd72720_irq_chip` plus large `regmap_irq` tables map hardware status bits to Linux IRQs.
  - `set_clk_mode()` reads DT property `rohm,clkout-open-drain`.
- Dependencies/integration:
  - Heavy use of regmap/regmap-irq and `devm_mfd_add_devices()`.
  - BD72720 depends on a second dummy I2C client at `0x4c`; wrapper addresses add `0x100` for the secondary page.
  - Power-key integration is delegated through `gpio-keys` and a shared static `gpio_keys_button`.
- Risks:
  - Global mutable `button` and `bd71828_dev` state means probe order and multi-device scenarios need care.
  - `bd71828_power_off()` busy-loops forever with SMBus accesses and `mdelay(500)`; this is intentional for poweroff but fragile if register writes fail.
  - BD72720 wrapper/non-wrapper regmap split is easy to misuse because only secondary-slave registers require address offsetting.
- Study notes: This file is mostly data-driven hardware description. The main logic worth tracing is `bd72720_do_regmaps()` and `bd71828_i2c_probe()`.
