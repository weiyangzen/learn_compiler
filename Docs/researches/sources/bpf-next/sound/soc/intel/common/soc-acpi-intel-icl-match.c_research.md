# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-icl-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-icl-match.c`
Ice Lake selector with one small I2S table and SDW topologies for headset + amp arrangements, including mono-amp fallback. Study the exported `_sdw_machines[]` because overlapping link masks encode policy; risk is the usual first-match sensitivity across similar topologies.
