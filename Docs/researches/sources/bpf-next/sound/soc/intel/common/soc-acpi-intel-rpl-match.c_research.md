# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-rpl-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-rpl-match.c`
Raptor Lake selector covering I2S boards and many SoundWire permutations for RT711/RT1316/RT1318/RT714 plus CS42L43. Core symbols are the exported `snd_soc_acpi_intel_rpl_machines[]` and `_sdw_machines[]`; risks are repetitive overlapping link masks and identical codec IDs whose resolution depends on table order and codec-list quirks.
