# Research: sources/bpf-next/include/sound/soc-acpi-intel-ssp-common.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-acpi-intel-ssp-common.h`
- Purpose: shared Intel SSP/I2S ACPI codec/amp detection metadata.
- Important symbols/config: defines ACPI HID strings for common Cirrus/Dialog/Everest/Maxim/Nuvoton/Realtek/TI parts; `enum snd_soc_acpi_intel_codec` classifies headphone codecs and speaker amps; helper APIs detect codec/amp type and map enum values to codec names or topology suffixes.
- Dependencies/integration/risk: used by Intel machine-selection and topology-name generation logic. Risk is enum/HID drift: detection code and suffix/name mapping must stay aligned with this enum ordering.
