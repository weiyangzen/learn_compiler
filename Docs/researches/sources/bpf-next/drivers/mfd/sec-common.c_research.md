# Research: sources/bpf-next/drivers/mfd/sec-common.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/sec-common.c`
- Purpose: Shared Samsung SxM PMIC core: DT parsing, IRQ init delegation, child-device registration, suspend/resume policy, and manual poweroff handling.
- Important symbols/config:
  - Static `mfd_cell` arrays describe child topology per PMIC family (`s5m8767`, `s2mpg10`, `s2mps11`, etc.).
  - `sec_pmic_probe()` allocates `struct sec_pmic_dev`, stores platform data, initializes IRQs through `sec_irq_init()`, chooses child set by `device_type`, and registers children.
  - `sec_pmic_suspend()` disables the PMIC IRQ during suspend to avoid regmap/RTC access before the I2C controller resumes.
  - `sec_pmic_shutdown()` optionally clears PWRHOLD for manual poweroff on supported chips.
- Dependencies/integration:
  - Shared by direct-I2C (`sec-i2c.c`) and ACPM (`sec-acpm.c`) frontends.
  - Depends on named child drivers like `s2mpg10-meter`, `s2mpg10-rtc`, `s2mps13-clk`, etc.
  - IRQ domain comes from `sec_irq_init()` and is passed into `devm_mfd_add_devices()`.
- Risks:
  - Only some device types support revision dumping or manual poweroff; others are silently skipped or warned.
  - Suspend logic assumes disabling the PMIC IRQ is the right fix for RTC alarm behavior.
- Study notes: This is the central policy layer for Samsung PMIC families; transport-specific code mostly feeds into it.
