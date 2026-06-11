# Research: sources/bpf-next/drivers/net/can/flexcan/Makefile

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/flexcan/Makefile`
Kbuild file for `flexcan`, assembling `flexcan-core.o` and `flexcan-ethtool.o` into the module when `CONFIG_CAN_FLEXCAN` is enabled. It only describes object composition, but it shows that ethtool support is split from core logic. No runtime semantics are visible here.
