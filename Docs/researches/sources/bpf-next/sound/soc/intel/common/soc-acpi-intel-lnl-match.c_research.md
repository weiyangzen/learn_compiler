# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-lnl-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-lnl-match.c`
Lunar Lake is SDW-heavy here: empty I2S list, large exported `_sdw_machines[]`, mockup-first ordering, SDCA machine checks, and many aggregated multi-amp endpoint layouts. Key dependencies are `sof-function-topology-lib`, `soc-acpi-intel-sdca-quirks.h`, and mockup tables; risks are high table-order sensitivity and the need to understand `machine_check` callbacks because some entries only apply when RT712-VB peripherals are detected.
