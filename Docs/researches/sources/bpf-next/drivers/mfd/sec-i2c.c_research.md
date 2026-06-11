# Research: sources/bpf-next/drivers/mfd/sec-i2c.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/sec-i2c.c`
- Purpose: Direct-I2C frontend for Samsung SxM PMIC families.
- Important symbols/config:
  - `struct sec_pmic_i2c_platform_data` binds a regmap config to a `device_type`.
  - Per-family regmap configs mostly differ in `max_register` and `volatile_reg` policy.
  - Probe picks match data, creates PMIC regmap with `devm_regmap_init_i2c()`, and delegates everything else to `sec_pmic_probe()`.
- Dependencies/integration:
  - Reuses shared shutdown and PM logic from `sec-common.c`.
  - OF compatibles map to pdata structs for `s2dos05`, `s2mpa01`, `s2mps11/13/14/15`, `s2mpu02/05`, `s5m8767`.
- Risks:
  - Identity validation is by compatible match only; no explicit chip ID read here.
  - Multiple families reuse `s2mps11_volatile()`; that is compact but couples volatility policy across devices.
- Study notes: This file is intentionally small; the real logic is split into regmap config selection here and shared core/IRQ handling elsewhere.
