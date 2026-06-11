# Research: sources/bpf-next/sound/hda/core/intel-sdw-acpi.c

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/intel-sdw-acpi.c`
- Purpose: ACPI namespace scan and firmware-property parsing for Intel SoundWire controller discovery and enabled-link mask computation.
- Important symbols: module params `sdw_link_mask` and `sdw_ctrl_addr`; `is_link_enabled()`, `sdw_intel_scan_controller()`, namespace callback `sdw_intel_acpi_cb()`, exported `sdw_intel_acpi_scan()`.
- Dependencies/config: Uses ACPI handle walking under the parent `HDAS` scope, Intel-specific `_ADR` filtering (`SDW_LINK_TYPE` in bits 31..28), and firmware properties like `mipi-sdw-manager-list`, `mipi-sdw-master-count`, `intel-quirk-mask`.
- Integration role: Produces `struct sdw_intel_acpi_info` consumed later by SoundWire controller probe/startup to know which links firmware exposes and permits.
- Risks: Discovery is firmware-shape dependent; missing properties or unexpected namespace placement returns failure. The module params can mask out links or override the expected controller `_ADR`, which is useful for bring-up but also easy to misconfigure.
- Study notes: The code separates “controller exists” from “link enabled”; final `link_mask` is the intersection of firmware list, per-link firmware subproperties, and optional module override.
