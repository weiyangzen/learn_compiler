# Research: sources/bpf-next/drivers/platform/x86/hp/tc1100-wmi.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/tc1100-wmi.c`
- Purpose: minimal WMI extras driver for HP Compaq TC1100 tablet wireless and jog-dial state.
- Important symbols/config: single GUID `C364AC71-36DB-495A-8494-B439D472A505`; instance IDs `1` and `2`; sysfs attrs `wireless` and `jogdial`; suspend/resume caches and restores both values.
- Dependencies/integration: uses `wmi_query_block()` / `wmi_set_block()` directly, plus a synthetic `platform_device` and `platform_driver_probe()`.
- Risks/study notes: sysfs show path returns `"Read error\n"` text instead of errno on failures; uses deprecated-style permission macros (`S_IRUGO`, `S_IWUSR`) and `simple_strtoul`; logic is intentionally tiny and device-specific.
