# Research: sources/bpf-next/sound/soc/amd/acp/amd-acpi-mach.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/amd-acpi-mach.c`
- Purpose: non-SoundWire ACPI machine tables for AMD ACP legacy platforms.
- Important symbols: codec-list filters `amp_rt1019` and `amp_max`; exported arrays `snd_soc_acpi_amd_acp_machines`, `snd_soc_acpi_amd_rmb_acp_machines`, `snd_soc_acpi_amd_acp63_acp_machines`, and `snd_soc_acpi_amd_acp70_acp_machines`.
- Dependencies/integration: selected by the PCI layer via `chip->machines`.
- Risks: purely declarative, but `drv_name` and `id` strings must stay aligned with the actual platform drivers and ACPI IDs.
- Study notes: this is the bridge from ACPI IDs like `ESSX8336` or `AMDI0052` to the platform-driver names used elsewhere in the subset.
