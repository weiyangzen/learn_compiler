# Research: sources/bpf-next/drivers/regulator/da9211-regulator.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/da9211-regulator.c`
- Purpose: I2C regulator driver for DA9211/12/13/14/15 and DA9223/24/25 multi-buck families, with DT/platform-data parsing, per-chip current limits, optional enable GPIOs, and overcurrent IRQ handling.
- Important symbols: `struct da9211`, `da9211_regmap_range[]` for paged register access, per-chip current tables (`da9211_current_limits`, etc.), `da9211_buck_ops`, and `DA9211_BUCK()` macro-generated descriptors.
- Configuration: driver reads `DA9211_REG_DEVICE_ID` to classify chips into `DA9211`, `DA9213`, or `DA9215` current-limit behavior; DT parsing expects `regulators` children named `BUCKA`/`BUCKB` and optional `enable` GPIOs.
- Dependencies: I2C/regmap/regulator core, GPIO consumer API, regulator DT parsing, dt-binding mode constants `dlg,da9211-regulator.h`, local paged-register header.
- Integration role: probe sets up paged regmap, loads/derives `pdata`, validates whether platform declared one or two bucks matches `CONFIG_E.SLAVE_SEL`, registers active regulators, unmasks matching overcurrent IRQ bits, and installs a threaded IRQ handler.
- Risks/study notes: `da9211_regulator_init()` uses platform-declared `num_buck` as a hard consistency check against hardware configuration; only overcurrent IRQs are surfaced, even though the header exposes more events; current-limit programming packs both bucks into `DA9211_REG_BUCK_ILIM` via nibble shifts.
