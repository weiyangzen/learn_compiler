# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cml-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cml-match.c`
Comet Lake I2S and SoundWire match tables, including multiple identical `10EC5682` entries distinguished only by codec-list quirk data and a comment explicitly stating ordering matters. Study `snd_soc_acpi_intel_cml_machines[]` and `_sdw_machines[]`; the main risk is first-match behavior combined with BIOSes that over-enable links, handled here through intentionally overlapping link masks.
