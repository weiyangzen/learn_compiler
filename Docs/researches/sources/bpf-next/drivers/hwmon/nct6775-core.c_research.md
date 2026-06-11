# Research: sources/bpf-next/drivers/hwmon/nct6775-core.c

Source group: `group-001891-f583dee579ff`
Grouped report: `Docs/researches/groups/group-001891-f583dee579ff_research.md`

## `sources/bpf-next/drivers/hwmon/nct6775-core.c`
- Purpose: shared core for the NCT6106/NCT6116/NCT677x/NCT679x family, containing chip tables, register-format knowledge, sensor discovery, caching, conversions, sysfs template generation, and most read/write policy.
- Important symbols/config: huge per-chip register/label tables, exported helpers `nct6775_reg_is_word_sized()`, `nct6775_update_device()`, `nct6775_probe()`, conversion helpers for fan/voltage/temp, and the template-group machinery used to build `in`, `fan`, `temp`, `tsi_temp`, and `pwm` attribute sets.
- Dependencies: depends on `nct6775.h` for the shared device struct and transport hooks, `lm75.h` for temp encoding, and a regmap backend supplied by platform or I2C transports; exports symbols in namespace `HWMON_NCT6775`.
- Integration role: `nct6775_probe()` is the central bring-up path. It binds chip-specific register tables into `struct nct6775_data`, discovers active temperature sources, optionally remaps unused monitor slots for fan-control sensors, initializes hardware, then registers all hwmon groups.
- Risks: this file is table-heavy and behavior changes depend on exact register assignments; many `is_visible()` paths depend on attribute-array order comments remaining exact; probe is not purely observational because `add_temp_sensors()` and init paths may reprogram temp-source or fan-divider related registers.
- Study notes: caching is centralized in `nct6775_update_device()` with a ~1.5 second refresh window; read-only transports are supported via `nct6775_attr_mode()` but the core still attempts writes during probe/init, which matters for the I2C backend’s dummy writer; fan handling differs sharply by chip (`8/13/16-bit` counters vs direct RPM).
