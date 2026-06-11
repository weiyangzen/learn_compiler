# Research: sources/bpf-next/drivers/input/misc/soc_button_array.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/soc_button_array.c`
Large ACPI SoC tablet button-array enumerator that either uses built-in button tables for known ACPI IDs or parses ACPI0011 `_DSD` button descriptors, then spawns one or two `gpio-keys` child devices separated by autorepeat behavior. Important symbols are `struct soc_button_info`, `soc_button_get_button_info()`, `soc_button_device_create()`, DMI quirk tables for low-level IRQs and invalid ACPI GPIO indexes, and MSHW0040 `_DSM` filtering. Dependencies are ACPI object parsing, DMI, GPIO descriptor lookup, `gpio-keys` platform data, and child platform-device registration. Integration role is glue between firmware-described tablet buttons and the generic gpio-keys driver; study risks center on firmware quirks, ignored `-EPROBE_DEFER` during GPIO lookup, and device-specific IRQ-type workarounds.
