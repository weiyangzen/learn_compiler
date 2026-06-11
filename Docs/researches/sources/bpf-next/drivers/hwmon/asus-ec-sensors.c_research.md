# Research: sources/bpf-next/drivers/hwmon/asus-ec-sensors.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/asus-ec-sensors.c`
- Purpose: ASUS motherboard EC hwmon driver keyed by DMI; it maps a board to `ec_board_info` (`sensors` bitmask, `mutex_path`, `family`), then chooses a family-specific `sensors_family_*[]` register map and exposes temps/voltage/current/fans through hwmon.
- Important symbols/config: `sensor_address` packs `{index, bank, size}`; `setup_sensor_data()` derives active sensors, unique banks, and register span from the bitmask; `setup_lock_data()` selects AML mutex vs `ACPI_GLOBAL_LOCK_PSEUDO_PATH`; `asus_ec_block_read()` minimizes bank switches and fills a flat byte buffer; values are decoded by `get_sensor_value()` and scaled by `scale_sensor_value()`.
- Integration/risk/study notes: depends on ACPI EC accessors (`ec_read/ec_write`), DMI matching, and hwmon dynamic channel construction in `asus_ec_probe()`. Main risks are table maintenance errors (board bitmask must match family array entries; arrays must stay sorted by `(bank << 8) + index`), firmware/driver EC races despite locking, and the hardcoded assumption that all temperature fields are signed.
