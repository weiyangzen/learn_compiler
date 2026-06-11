# Research: sources/bpf-next/drivers/i2c/i2c-core-of.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-core-of.c`
- Purpose: OF-specific I2C child discovery, `i2c_board_info` extraction, OF matching, and dynamic DT add/remove handling.
- Important symbols: `of_i2c_get_board_info()`, `of_i2c_register_devices()`, `i2c_of_match_device()`, and `i2c_of_notifier` under `CONFIG_OF_DYNAMIC`.
- Configuration/data flow: reads `reg`, strips `I2C_TEN_BIT_ADDRESS`/`I2C_OWN_SLAVE_ADDRESS`, maps `host-notify` and `wakeup-source` into client flags, and sets `info->fwnode` to the OF node.
- Dependencies: OF helpers, `of_alias_from_compatible()`, core client creation via `i2c_new_client_device()`, and notifier infrastructure for runtime DT reconfiguration.
- Integration role: adapter registration in `i2c-core-base.c` calls `of_i2c_register_devices()` to populate DT-described children; match fallback also supports sysfs-created clients by string-comparing against compatible names.
- Risks: `OF_POPULATED` flag handling is central to avoiding duplicate instantiation; dynamic notifier code must coordinate with `fw_devlink` and reference counts carefully.
- Study notes: the sysfs fallback in `i2c_of_match_device_sysfs()` is easy to miss but explains why a manually created client named like a compatible string can still bind to an OF-table driver.
