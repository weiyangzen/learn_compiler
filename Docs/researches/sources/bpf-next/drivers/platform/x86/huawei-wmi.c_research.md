# Research: sources/bpf-next/drivers/platform/x86/huawei-wmi.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/huawei-wmi.c`
- Purpose: Huawei laptop extras driver for hotkeys, mic-mute LED, Fn-lock, battery charge thresholds, and debugfs WMI experimentation.
- Important symbols/config: modern HWMI GUIDs plus legacy WMI0 GUIDs; `huawei_wmi_cmd()` handles either package or `0x104`-byte buffer responses and retries failed commands once; DMI quirks for battery reset, EC-based micmute, brightness reporting; sysfs for battery thresholds and `fn_lock_state`.
- Dependencies/integration: uses WMI/ACPI, sparse-keymap input, LED class, `acpi_battery_hook`, debugfs, DMI quirking, and a synthetic `platform_device`.
- Risks/study notes: response parsing is vendor-format-specific and intentionally tolerant; debugfs exposes raw arbitrary HWMI calls, useful for reverse engineering but not a stable ABI; some models require an EC fallback path for mic-mute LED rather than WMI.
