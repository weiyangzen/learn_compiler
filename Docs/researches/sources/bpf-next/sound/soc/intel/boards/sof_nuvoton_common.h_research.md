# Research: sources/bpf-next/sound/soc/intel/boards/sof_nuvoton_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_nuvoton_common.h`
- Purpose: Header for NAU8318 helper definitions.
- Important symbols/config: Defines `NAU8318_CODEC_DAI`, `NAU8318_DEV0_NAME`, and `nau8318_set_dai_link()`.
- Dependencies/integration: Relies on `NAU8318_ACPI_HID` from Intel SSP common headers.
- Risks/study notes: The DAI macro is `"nau8315-hifi"` even though the helper is named NAU8318; that mismatch is intentional in visible code and worth verifying against codec driver naming.
