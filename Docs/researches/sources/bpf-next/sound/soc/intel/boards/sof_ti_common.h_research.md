# Research: sources/bpf-next/sound/soc/intel/boards/sof_ti_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_ti_common.h`
- Purpose: Header for TAS2563 helper definitions.
- Important symbols/config: Defines `TAS2563_CODEC_DAI`, `TAS2563_DEV0_NAME`, and `sof_tas2563_dai_link()`.
- Dependencies/integration: Depends on `TAS2563_ACPI_HID` from Intel SSP common headers.
- Risks/study notes: Only exposes link patching, not codec-conf helpers, matching the simpler single-device model in the C file.
