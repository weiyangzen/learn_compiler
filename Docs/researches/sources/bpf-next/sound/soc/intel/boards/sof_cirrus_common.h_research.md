# Research: sources/bpf-next/sound/soc/intel/boards/sof_cirrus_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_cirrus_common.h`
- Purpose: Header exposing CS35L41 helper entry points and canonical ACPI-based device naming macros.
- Important symbols/config: Defines `CS35L41_CODEC_DAI` and four `"i2c-<HID>:0N"` device-name macros; declares `cs35l41_set_dai_link()` and `cs35l41_set_codec_conf()`.
- Dependencies/integration: Relies on `CS35L41_ACPI_HID` from Intel SSP common headers.
- Risks/study notes: Naming macros are used to build codec-conf identities; mismatch with actual enumeration would break prefix routing.
