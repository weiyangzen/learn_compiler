# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-mtl-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-mtl-match.c`
Meteor Lake match file combines I2S selection with the largest SDW topology matrix in this subset: RT7xx, RT13xx, CS42L43, CS35L56/63, TAS2783, mockups, function-topology callbacks, and SDCA quirks. Study the exported `_sdw_machines[]` plus partial-array `num_adr` usage and feedback endpoint groupings; risks include heavy order dependence, reused tplg filenames across distinct feedback/aggregation layouts, and many assumptions baked into endpoint ordering.
