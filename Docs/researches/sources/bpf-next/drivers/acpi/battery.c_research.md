# Research: sources/bpf-next/drivers/acpi/battery.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/battery.c`
- ACPI battery platform driver that translates firmware methods (`_STA`, `_BIF`/`_BIX`, `_BST`, `_BTP`) into the Linux `power_supply` model; it also exports a small hook API so other drivers can add/remove battery-specific sysfs behavior.
- Key pieces are `struct acpi_battery`, the `state_offsets`/`info_offsets`/`extended_info_offsets` tables plus `extract_package()`, quirk flags (`PERCENTAGE_CAPACITY`, `THINKPAD_MAH`, `DEGRADED_FULL_CHARGE`), and property tables that switch between charge-based vs energy-based reporting depending on `power_unit`.
- Integration/risk notes: probe/update path is `acpi_battery_update_retry()` -> info/state fetch -> `sysfs_add_battery()` -> ACPI notify/PM notifier; code is heavily firmware-quirk driven, unit changes can force unregister/re-register of the power supply, and global hook lists plus hotplug/remove paths make ordering/locking correctness important.
