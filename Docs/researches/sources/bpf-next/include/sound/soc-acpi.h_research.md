# Research: sources/bpf-next/include/sound/soc-acpi.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-acpi.h`
- Purpose: generic ASoC ACPI machine-description and ACPI/SoundWire discovery header.
- Important symbols/config: key structures are `snd_soc_acpi_package_context`, `snd_soc_acpi_mach_params`, `snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, `snd_soc_acpi_link_adr`, `snd_soc_acpi_mach`, and `snd_soc_acpi_codecs`; quirk bits such as `SND_SOC_ACPI_TPLG_INTEL_SSP_NUMBER`, `..._DMIC_NUMBER`, `..._AMP_NAME`, and `..._CODEC_NAME` drive topology filename selection; ACPI-disabled builds get inline NULL/false stubs.
- Dependencies/integration/risk: ties ACPI IDs, optional `_ADR` endpoint/link descriptions, SOF topology naming, quirk callbacks, and SoundWire slave discovery into one machine-selection contract. Study note: `snd_soc_acpi_mach` is the central object, and many fields are optional, so callers must respect the presence or absence of quirk callbacks, topology split callbacks, and SSID/link metadata.
