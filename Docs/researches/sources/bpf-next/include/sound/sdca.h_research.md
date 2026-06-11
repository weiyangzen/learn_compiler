# Research: sources/bpf-next/include/sound/sdca.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/sdca.h`
- Core SoundWire Device Class Audio discovery/registration helpers and metadata.
- Important symbols: `sdca_function_desc`, `sdca_device_data`, `sdca_quirk` enum, and ACPI/SDW lookup/register helpers.
- Dependencies: ACPI, firmware nodes, SoundWire slave types, Kconfig.
- Integration role: discovers SDCA functions from firmware and registers per-function devices on SDW slaves.
- Risks/study notes: function count is capped at `SDCA_MAX_FUNCTION_COUNT`; quirk handling is explicit and likely essential for real hardware variation.
