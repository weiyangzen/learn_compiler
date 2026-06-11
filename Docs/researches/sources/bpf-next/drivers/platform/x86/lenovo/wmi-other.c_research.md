# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-other.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-other.c`
- Purpose: Lenovo “Other Mode” driver that exposes tunables via `firmware_attributes_class` and fan RPM control/reporting via HWMON.
- Important symbols: `LENOVO_OTHER_MODE_GUID`; fan-related constants and attribute ID builders; `struct lwmi_om_priv`; notifier API `lwmi_om_register_notifier()`; HWMON methods `lwmi_om_fan_get_set()`, `lwmi_om_hwmon_read()/write()`; fw-attributes helpers and macros.
- Dependencies/integration: This is the main consumer of `wmi-capdata` component data, `wmi-gamezone` thermal-mode queries, and `wmi-helpers` method evaluation. It also uses `firmware_attributes_class` and `hwmon`.
- Behavior details: On component bind it acquires `cd00` and `cd01` lists plus optional fan-test data callback. Fan HWMON exposure is conditional on capdata support bits and optional min/max RPM constraints; sysfs tunables for CPU PPT-related limits are generated from static attribute-group macros and are writable only in custom thermal mode.
- Risks: HWMON visibility and write behavior are affected by module params `expose_all_fans` and `relax_fan_constraint`, both explicitly marked unsafe/cautionary. `last_target` is cached locally and may diverge from firmware if the EC changes it outside this driver. Attribute writes validate range but not step alignment.
- Study notes: This file is the integration hub of the Lenovo stack: components provide metadata, GameZone provides mode context, and this driver turns both into Linux-facing sysfs/HWMON interfaces.
