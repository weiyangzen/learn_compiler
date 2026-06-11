# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-byt-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-byt-match.c`
Baytrail machine-selection tables with DMI callbacks that redirect generic matches to `byt_rt5672` or `byt_pov_p1006w`. The integration role is legacy SST/SoF machine-driver choice from codec IDs plus board quirks; risk centers on global mutable `byt_machine_id` and the dependence on DMI matching side effects before returning the final machine entry.
