# Research: sources/bpf-next/drivers/soundwire/dmi-quirks.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/dmi-quirks.c`
Purpose: DMI-based `_ADR` remapping table for systems with incorrect BIOS SoundWire device addresses or link placement. Important symbols: `struct adr_remap`, quirk tables `intel_tgl_bios`, `dell_sku_0A3E`, `hp_omen_16`, `intel_rooks_county`, DMI match table `adr_remap_quirk_table`, and exported `sdw_dmi_override_adr()`. Dependencies: DMI subsystem and SoundWire bus logging context.

Integration role: lets firmware-based slave discovery normalize broken ACPI `_ADR` values to the hardware addresses expected by enumeration and driver matching. Risks/study notes: quirks are exact-table replacements, so maintenance burden is platform-specific and static; only the systems listed here are handled.
