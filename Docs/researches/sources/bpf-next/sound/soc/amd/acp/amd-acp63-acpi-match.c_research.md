# Research: sources/bpf-next/sound/soc/amd/acp/amd-acp63-acpi-match.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/amd-acp63-acpi-match.c`
- Purpose: ACPI ADR and machine-description tables for ACP6.3 SoundWire and SOF-SoundWire enumeration.
- Important symbols: endpoint templates (`single_endpoint`, grouped speaker endpoints, `cs42l43_endpoints`, etc.); many `snd_soc_acpi_adr_device` arrays for Realtek/Cirrus/TI topologies; exported machine arrays `snd_soc_acpi_amd_acp63_sof_sdw_machines` and `snd_soc_acpi_amd_acp63_sdw_machines`.
- Dependencies/integration: consumed by ACP machine-selection code and the SDW machine drivers through `mach-config.h` and `sound/soc-acpi.h`.
- Risks: table correctness is ABI-critical; mismatched ADRs, link masks, or endpoint numbering would silently select the wrong topology.
- Study notes: this file is declarative; the main thing to track is which `drv_name` each table selects (`amd_sdw` vs `amd_sof_sdw`) and whether a topology spans link 0, link 1, or both.
