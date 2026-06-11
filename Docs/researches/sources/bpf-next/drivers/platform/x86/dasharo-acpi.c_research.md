# Research: sources/bpf-next/drivers/platform/x86/dasharo-acpi.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dasharo-acpi.c`
- Purpose: ACPI hwmon driver for Dasharo firmware, exposing temperature, fan tach, and fan PWM readings through generic ACPI methods.
- Important symbols:
  - Feature/group enums: `dasharo_feature`, `dasharo_temperature`, `dasharo_fan`.
  - `struct dasharo_capability` and `struct dasharo_data` cache discovered `(group,index)` channel descriptors and labels.
  - ACPI methods: `GFCP` for capability counts, `GTMP` for temperatures, `GFTH` for fan RPM, `GFDC` for PWM duty.
- Dependencies/config: ACPI platform device with HID `DSHR0001`; hwmon subsystem; `MILLIDEGREE_PER_DEGREE` conversion for temperatures.
- Integration role:
  - `dasharo_probe()` enumerates capabilities per feature/group, stores names like `"CPU Package 0"`, then registers one hwmon device.
  - Visibility is dynamic: the static 24-channel hwmon tables are masked by `dasharo_hwmon_is_visible()`.
- Risks:
  - `MAX_GROUPS_PER_FEAT` is 8 while only a subset of `dasharo_group_names` is initialized; unexpected firmware group indices could yield NULL names in `scnprintf()`.
  - All channels are read-only; no write path for PWM even though it is exposed as hwmon `pwm`.
  - Capability discovery failure becomes silent omission (`count <= 0` just skips the group).
- Study notes: this driver is almost entirely a thin ACPI-to-hwmon adapter; the key logic is discovery/caching of channel metadata.
