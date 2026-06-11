# Research: sources/bpf-next/sound/soc/amd/acp-config.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp-config.c`
Purpose: ACP machine/config selection helper exporting platform flags and ACPI machine tables for AMD SOF/legacy routing decisions.

- Important symbols: `config_table[]` DMI-based overrides for older ACP revisions, `snd_amd_acp_find_config()`/`snd_amd_acp_acpi_find_config()`, mutable global `acp_quirk_data`, and exported `snd_soc_acpi_amd_*_sof_machines[]` tables.
- Dependencies: PCI revision/device ID, ACPI property `"acp-audio-config-flag"`, DMI matching, `mach-config.h`, and SOF AMD ACP definitions from `../sof/amd/acp.h`.
- Integration role: on ACP 7.0+ it prefers BIOS/ACPI flags unless overridden by a DMI blacklist; on older revisions it falls back to DMI tables; machine arrays provide codec-ID-to-driver/topology/firmware mapping for later ACPI machine discovery.
- Risks: `acp_quirk_data` is global mutable state shared through `.pdata` pointers into machine tables; DMI table maintenance is critical because mismatches change whether SOF or legacy drivers bind.
- Study notes: this file does not register devices itself; it supplies policy and lookup tables consumed elsewhere.
