# Research: sources/bpf-next/sound/soc/amd/acp/amd-acp70-acpi-match.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/amd-acp70-acpi-match.c`
- Purpose: ACP7.0/7.1 ACPI ADR and machine tables for SDW and SOF-SDW.
- Important symbols: reuses many ACP63-style endpoint patterns, adds newer Realtek/TAS/SDCA combinations, and exports `snd_soc_acpi_amd_acp70_sdw_machines` plus `snd_soc_acpi_amd_acp70_sof_sdw_machines`; one entry uses `machine_check = snd_soc_acpi_amd_sdca_is_device_rt712_vb`.
- Dependencies/integration: depends on optional `soc-acpi-amd-sdca-quirks.h` helper and the ACP70 SDW machine drivers.
- Risks: like the ACP63 table file, this is highly data-sensitive; mixed-link arrangements such as `acp70_rt1320_l0_rt722_l1` and `acp70_rt721_l1u0_tas2783x2_l1u8b` are easy places for descriptor drift.
- Study notes: the file shows ACP70’s broader platform matrix and where quirk-based filtering is introduced for SDCA-compatible devices.
