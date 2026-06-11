# Research: sources/bpf-next/sound/soc/amd/renoir/rn-pci-acp3x.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/renoir/rn-pci-acp3x.c`
- Purpose: Renoir ACP PCI parent driver, handling hardware init/deinit, DMIC presence policy, DMI quirks, MSI enablement, and child platform-device creation.
- Important symbols/config: module params `acp_power_gating` and `dmic_acpi_check`, `rn_acp_init()/deinit()`, DMI quirk table `rn_acp_quirk_table`, probe `snd_rn_acp_probe()`, child names `"acp_rn_pdm_dma"`, `"dmic-codec"`, `"acp_pdm_mach"`.
- Dependencies/integration: uses `snd_amd_acp_find_config()`, ACPI `_WOV` to detect DMIC, and DMI overrides to suppress device creation on listed Lenovo systems. Runtime/system PM delegates to ACP init/deinit.
- Risks/study notes: probe fails entirely when DMIC is absent; unlike Pink Sardine, there is no mixed-device fallback. MSI is optional and disabled on unwind/remove. The DMI override path intentionally treats matching systems as “mic not present” even if ACPI reports `_WOV`.
