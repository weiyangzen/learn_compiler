# Research: sources/bpf-next/drivers/hwmon/asus_atk0110.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/asus_atk0110.c`
- Purpose: ACPI `ATK0110` hwmon driver supporting two firmware interfaces: legacy per-class methods (`RTMP/RVLT/RFAN`) and newer multiplexed `GGRP/GITM/SITM`; it enumerates ACPI sensor packages into sysfs attributes.
- Important symbols/config: `atk_data` holds interface handles, sensor counts, EC state, and attribute groups; `validate_hwmon_pack()` enforces old/new package layouts; `atk_add_sensor()` converts ACPI descriptors into `atk_sensor_data` with `input/label/limit1/limit2` files; `new_if` module param and `atk_force_new_if[]` override broken firmware heuristics.
- Integration/risk/study notes: integrates as an ACPI platform driver, optionally enabling/disabling an embedded controller via `ATK_EC_ID` and exposing extra inspection via debugfs. Risks are firmware inconsistency between old/new interfaces, dynamic sysfs layout built from untrusted ACPI packages, and partial EC management failure paths around probe/remove.
