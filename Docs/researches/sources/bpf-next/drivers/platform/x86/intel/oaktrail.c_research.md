# Research: sources/bpf-next/drivers/platform/x86/intel/oaktrail.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/oaktrail.c`
- Purpose: legacy OakTrail platform extras providing rfkill switches and EC-backed backlight control.
- Important symbols: fixed EC addresses/masks for radios and backlight, `oaktrail_rfkill_new()`, `oaktrail_backlight_init()`, DMI gate with optional `force` parameter.
- Dependencies/integration: ACPI EC ops, rfkill, backlight, synthetic platform device/driver pair.
- Risks/study notes: almost everything is hardcoded EC protocol; `set_backlight_brightness()` compares a `u8` against `< 0`, which is meaningless but harmless; load is rejected unless DMI matches or `force=1`.
