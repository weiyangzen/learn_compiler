# Research: sources/bpf-next/drivers/macintosh/therm_adt746x.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/therm_adt746x.c`
Purpose: thermostat/fan controller driver for ADT7460/ADT7467 devices on iBook G4 / Aluminum PowerBook G4.

Important symbols/configuration: sensor/fan register arrays (`TEMP_REG`, `LIMIT_REG`, `MANUAL_MODE`, `FAN_SPEED`, `FAN_SPD_SET`); module params `limit_adjust`, `fan_speed`, `verbose`; per-device `struct thermostat`; monitor thread `monitor_task()`; sysfs compatibility attributes created on a synthetic `"temperatures"` platform device.

Dependencies: I2C client API, OF properties such as `hwsensor-params-version` and `hwsensor-location`, kernel thread/freezer, platform device creation for ABI compatibility.

Integration role: I2C driver initializes chip mode and thermal limits, optionally forces manual fan control, spawns a 2-second monitoring thread, and exports temperature/fan-limit interfaces via legacy-style sysfs files.

Risks: many I2C helpers ignore partial-success corner cases beyond basic checks; global module params affect all devices; no locking around thread vs sysfs accesses to chip state; uses deprecated-style APIs like `simple_strtol` and manual `DEVICE_ATTR` permissions.

Study notes: in manual mode it computes a step ladder from `fan_speed` to `255` over seven levels; ADT7467 only controls one fan path; driver stores original overtemp limits and restores them on removal.
