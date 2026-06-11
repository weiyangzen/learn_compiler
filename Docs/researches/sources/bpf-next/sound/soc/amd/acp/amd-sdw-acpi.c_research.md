# Research: sources/bpf-next/sound/soc/amd/acp/amd-sdw-acpi.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/amd-sdw-acpi.c`
- Purpose: helper to scan AMD SoundWire controller ACPI properties.
- Important symbols: `amd_sdw_scan_controller()` reads `mipi-sdw-manager-list`, checks that the manager count does not exceed `info->count`, and stores the resulting bitmask in `info->link_mask`.
- Dependencies/integration: depends on ACPI/fwnode APIs and exports into namespace `SND_AMD_SOUNDWIRE_ACPI`.
- Risks: returns `-EINVAL` for both missing property and “zero managers”, so callers do not get fine-grained failure reasons.
- Study notes: `hweight32(sdw_bitmap)` is the key count calculation; the helper trusts the bitmap encoding provided by firmware.
