# Research: sources/bpf-next/drivers/iio/magnetometer/st_magn_i2c.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_i2c.c`
- Purpose/integration: I2C transport frontend for the ST magnetometer core. It resolves device naming from OF/I2C IDs, configures bus access through `st_sensors_i2c_configure()`, powers the part, then calls `st_magn_common_probe()`.
- Key symbols/config: `st_magn_of_match[]` maps compatible strings to the shared name constants; `st_magn_i2c_probe()` uses `st_sensors_dev_name_probe()` to normalize the runtime name and `st_magn_get_settings()` from the core to select the settings block.
- Risks/study notes: nearly all behavior is inherited from the core and `st_sensors_i2c`; breakage here is typically name/compatible mismatch or transport configuration failure rather than measurement logic.
