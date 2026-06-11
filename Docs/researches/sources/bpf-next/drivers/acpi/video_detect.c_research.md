# Research: sources/bpf-next/drivers/acpi/video_detect.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/video_detect.c`
Purpose: ACPI backlight policy selection. It decides which backlight interface wins on a machine: ACPI video, native GPU, vendor-specific, `nvidia_wmi_ec`, Apple gmux, Dell UART, or none.

Important symbols/configuration: `acpi_video_parse_cmdline()` maps the global `acpi_video_backlight_string` to `enum acpi_backlight_type`. `video_detect_dmi_table[]` is the dominant quirk database; callbacks set `acpi_backlight_dmi`. `find_video()` walks ACPI namespace and accumulates `video_caps` via `acpi_is_video_device()`. `nvidia_wmi_ec_supported()` is `CONFIG_X86`-gated and probes WMI brightness source. Core API is `__acpi_video_get_backlight_type(bool native, bool *auto_detect)`, exported.

Dependencies: ACPI namespace walking, DMI matching, PCI enumeration, WMI brightness GUID/methods, Apple gmux detection, Dell ACPI HID `DELL0501`, ChromeOS EC presence, and `acpi_osi_is_win8()`.

Integration role: Central arbitration point used by ACPI video and native/GPU backlight drivers. It memoizes probe results under `init_mutex` and allows later callers to mark native support via the `native` parameter.

Risks: Large DMI table is maintenance-heavy and order-sensitive. The selection logic intentionally prefers cmdline and DMI over runtime detection, so stale quirks can force wrong behavior. `native_available` is sticky once any caller passes `native=true`, which is deliberate but important for call ordering.

Study notes: The final fallback is nuanced: Win8-era systems return `acpi_backlight_none` instead of vendor to avoid registering broken vendor backlights before GPU KMS/native support appears.
