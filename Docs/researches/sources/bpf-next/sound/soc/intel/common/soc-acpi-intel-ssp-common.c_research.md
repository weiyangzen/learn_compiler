# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-ssp-common.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-ssp-common.c`
Purpose: shared Intel ASoC helper for mapping ACPI-discovered codecs/amps to internal `enum snd_soc_acpi_intel_codec` values, human-readable names, and topology suffixes.

Important symbols/configuration: `struct codec_map`, `CODEC_MAP_ENTRY`, the `codecs[]` and `amps[]` tables, and exported helpers `snd_soc_acpi_intel_detect_codec_type()`, `snd_soc_acpi_intel_detect_amp_type()`, `snd_soc_acpi_intel_get_codec_name()`, `snd_soc_acpi_intel_get_codec_tplg_suffix()`, `snd_soc_acpi_intel_get_amp_tplg_suffix()`.

Dependencies/integration: relies on ACPI HID macros and enum values from `sound/soc-acpi-intel-ssp-common.h`, plus `acpi_dev_present()` from the ACPI core. Machine drivers use this to choose runtime topology fragments and machine driver variants.

Risks/study notes: detection is first-match wins, so table order is policy; the comment about “monolithic components” in `amps[]` explains why shared codec/amp parts must be placed last. `get_codec_tplg_suffix()` only searches `codecs[]`, while amp suffix lookup is separate.
