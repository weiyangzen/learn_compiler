# Research: sources/bpf-next/drivers/mfd/da9150-core.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/da9150-core.c`
- Purpose: DA9150 MFD core over I2C, including QIF side-channel access, regmap wrappers, IRQ setup, and child registration for GPADC/charger/fuel gauge.
- Important symbols/config: paged regmap via `da9150_range_cfg`; exported helpers `da9150_read_qif()`, `da9150_reg_read/write()`, `da9150_set_bits()`, `da9150_bulk_read/write()`; regmap IRQ chip spans 4 event/mask registers.
- Dependencies/integration: probe creates normal regmap, derives a secondary QIF I2C address from `DA9150_CORE2WIRE_CTRL_A`, registers that as a dummy client, optionally injects platform data into the fuel-gauge MFD cell, then enables IRQ and child devices.
- Risks: `da9150_reg_read()` returns a `u8` even when `regmap_read()` fails, so callers can consume a bogus value after only logging an error; `da9150_devs[]` is a writable global mutated per-probe with `platform_data`, which is risky if multiple devices exist.
- Study notes: QIF raw read/write functions deliberately use separate STOP/START transactions because the hardware rejects repeated-start style access.
