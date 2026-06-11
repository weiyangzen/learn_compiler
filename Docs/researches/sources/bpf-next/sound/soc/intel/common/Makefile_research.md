# Research: sources/bpf-next/sound/soc/intel/common/Makefile

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/Makefile`
Build wiring for the shared Intel ASoC ACPI match library and optional SDCA quirks object. Its role is purely integration: the `snd-soc-acpi-intel-match-y` aggregate controls which per-platform machine-table sources are linked, so omissions here silently remove platform coverage.
