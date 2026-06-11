# Research: sources/bpf-next/drivers/hwmon/pmbus/acbel-fsg032.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/acbel-fsg032.c`
Purpose: PMBus driver for AcBel FSG032 PSU with a small debugfs extension for firmware version.

- Important symbols: `ACBEL_MFR_FW_REVISION`; `acbel_fsg032_probe()` validates `PMBUS_MFR_ID` and `PMBUS_MFR_MODEL`; `acbel_fsg032_info` declares supported PMBus sensor classes; `acbel_fsg032_init_debugfs()` adds `fw_version`.
- Dependencies: I2C/SMBus block reads, PMBus core, hwmon sysfs via PMBus, debugfs.
- Integration role: thin wrapper over `pmbus_do_probe()` after vendor/model gating.
- Risks: `strncmp(buf, "ACBEL", 5)` and model check assume returned block begins with raw string bytes and ignore short-length mismatches beyond the manual compare; debugfs only shows first 3 bytes of revision.
- Study notes: representative minimalist PMBus driver where quirks are limited to identity checks and extra observability.
