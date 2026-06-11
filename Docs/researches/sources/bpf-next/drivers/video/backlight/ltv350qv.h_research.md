# Research: sources/bpf-next/drivers/video/backlight/ltv350qv.h

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/ltv350qv.h`
Private register and bitfield definitions for the LTV350QV panel controller. It provides opcode constants, register addresses, and bitfield macros used by `ltv350qv.c` to assemble datasheet-defined power/interface/gamma programming sequences. Dependency role is purely compile-time ABI between the panel driver and controller register layout. Study note: many macros encode field positions directly and are only meaningful paired with the power-on sequence in the `.c` file.
