# Research: sources/bpf-next/drivers/iio/dac/cio-dac.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/cio-dac.c`
- Purpose: ISA IIO driver for Measurement Computing CIO-DAC boards, exposing up to 16 output voltage channels with raw read/write only.
- Important symbols/config: module parameter `base[]`, fixed `CIO_DAC_NUM_CHAN=16`, port-space regmap with `precious_reg` for every register because reads may trigger hardware transfer when the XFER jumper is fitted.
- Dependencies/integration/risk: uses ISA core, I/O port regmap, and static channel table; write path hard-limits values to 12-bit (`<=4095`) even though channel descriptors do not advertise scale/bit width. Study point: all variants are treated as 16 channels and no per-board feature differentiation is visible here.
