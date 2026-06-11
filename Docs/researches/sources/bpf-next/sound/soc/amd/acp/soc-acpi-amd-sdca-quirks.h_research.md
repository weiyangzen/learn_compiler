# Research: sources/bpf-next/sound/soc/amd/acp/soc-acpi-amd-sdca-quirks.h

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/soc-acpi-amd-sdca-quirks.h`
- Purpose: config-gated declaration wrapper for the RT712 VB quirk helper.
- Important symbols: real prototype under `CONFIG_SND_SOC_ACPI_AMD_SDCA_QUIRKS`, otherwise an inline stub returning `false`.
- Dependencies/integration: lets ACPI match tables compile regardless of whether the quirk module is enabled.
- Risks: when the config is off, any machine table entry relying on this filter becomes permanently unmatchable.
- Study notes: the stubbed-false behavior is intentional and worth remembering when reading ACP70 machine coverage.
