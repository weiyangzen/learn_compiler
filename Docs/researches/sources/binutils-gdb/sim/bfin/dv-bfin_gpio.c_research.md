# Research: sources/binutils-gdb/sim/bfin/dv-bfin_gpio.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_gpio.c`
Legacy GPIO block with data/direction registers, interrupt masks A/B, edge/level polarity control, and bidirectional per-pin ports. The important paths are `bfin_gpio_port_event()` for input sampling and interrupt generation, `bfin_gpio_forward_output()` for pushing output changes to connected devices, and `bfin_gpio_forward_ints()` for asserting the two interrupt outputs. It integrates both as a pin multiplexer surface and as an interrupt source to the SIC; main risks are the pointer-arithmetic trickery used for `*_clear/set/toggle` aliases, plus the usual reliance on exact struct/MMR layout.
