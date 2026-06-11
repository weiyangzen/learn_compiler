# Research: sources/bpf-next/drivers/acpi/acpi_video.c

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_video.c`
- Purpose: ACPI video bus driver for firmware-managed display outputs, backlight control, brightness hotkeys, EDID retrieval, and thermal cooling registration.
- Important symbols/config: module params `brightness_switch_enabled`, `allow_duplicates`, `report_key_events`, `hw_changes_brightness`, `device_id_scheme`, `only_lcd`; core structs `acpi_video_bus`, `acpi_video_device`, `acpi_video_device_attrib`; auxiliary driver `acpi_video_bus`; DMI quirk table `video_dmi_table`.
- Dependencies: ACPI methods `_DOS`, `_DOD`, `_ADR`, `_BCL`, `_BCM`, `_BQC`/`_BCQ`, `_DDC`; Linux backlight, input, thermal, PM notifier, PCI, DMI, auxiliary bus, notifier chain APIs.
- Integration role: probes ACPI companion devices on auxiliary bus, enumerates output devices, binds `_DOD` entries to child ACPI devices, optionally registers `/sys/class/backlight` devices, installs ACPI notify handlers, exports `acpi_video_register*`, `acpi_video_get_levels`, `acpi_video_get_edid`, and brightness-key ownership helpers for other drivers.
- Risks: firmware is heavily quirk-driven; `_BQC` may be invalid or index-based, so code mutates capabilities at runtime and falls back to cached brightness; duplicate ACPI video buses are possible; global state (`video_bus_head`, `may_report_brightness_keys`, `register_count`) means ordering/locking matters; `acpi_video_dev_register_backlight()` returns early if cooling-device registration fails, leaving partial backlight-only setup.
- Study notes: follow `acpi_video_bus_probe()` first, then `_DOD` enumeration, `_BCL` parsing in `acpi_video_get_levels()`, brightness event flow via delayed work, and DMI callbacks that rewrite behavior before registration.
