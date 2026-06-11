# Research: sources/bpf-next/drivers/platform/x86/msi-wmi.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/msi-wmi.c`
- Purpose: MSI WMI hotkey and backlight driver for WMI-capable notebooks.
- Important symbols: BIOS/event GUIDs, `msi_wmi_query_block()`, `msi_wmi_set_block()`, `backlight_map[]`, `msi_wmi_notify()`, event GUID selection table with `quirk_last_pressed`.
- Dependencies/integration: Uses raw WMI query/set block APIs, sparse-keymap input, and vendor backlight registration gated by `acpi_video_get_backlight_type()`.
- Behavior details: Installs one of two possible event GUID handlers, deduplicates noisy MSI event streams via a 50 ms `last_pressed` filter for one GUID, and optionally registers a 6-level platform backlight device using WMI instances 0/1.
- Risks: Backlight only works if firmware brightness values match `backlight_map[]`. Unknown events are logged but otherwise ignored. The deduplication quirk is timing-based and may suppress legitimate rapid presses.
- Study notes: Compared with `msi-laptop.c`, this is a much thinner WMI-native path focused on hotkeys and brightness only.
