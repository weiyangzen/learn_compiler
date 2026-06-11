# Research: sources/bpf-next/include/linux/mfd/syscon/atmel-mc.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/syscon/atmel-mc.h`
Older Atmel memory-controller/syscon register definitions for MC, EBI, SMC, SDRAMC, and burst flash controller. It is purely low-level layout and bitfield documentation used by memory-controller or board-init code. Study note: some macros appear malformed (`x` used instead of `n` in a few helper macros), which suggests consumers may avoid them or define local alternatives; that is a maintenance hotspot.
