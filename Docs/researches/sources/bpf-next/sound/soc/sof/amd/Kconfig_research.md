# Research: sources/bpf-next/sound/soc/sof/amd/Kconfig

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/Kconfig`
- Purpose: AMD SOF platform selection, shared ACP common layer, SoundWire support, and AMD-specific probe-client enablement.
- Important configuration: `SND_SOC_SOF_AMD_COMMON` selects SOF core, IPC3, PCI device support, Xtensa support, ACP probes, and ACPI helpers; platform toggles exist for Renoir, Vangogh, Rembrandt, ACP6.3, ACP7.0/7.1.
- SoundWire controls: `SND_SOC_SOF_AMD_SOUNDWIRE_LINK_BASELINE` hidden baseline; `SND_SOC_SOF_AMD_SOUNDWIRE` user-visible support depends on ACPI and `SOUNDWIRE_AMD`.
- Integration role: determines which AMD modules in `amd/Makefile` build and whether probe client registration hooks are enabled.
- Risks/study notes: most symbols are selected indirectly; SoundWire capability is split between generic link baseline and full SOF SoundWire enablement.
