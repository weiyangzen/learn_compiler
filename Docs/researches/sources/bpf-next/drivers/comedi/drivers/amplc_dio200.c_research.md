# Research: sources/bpf-next/drivers/comedi/drivers/amplc_dio200.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200.c`
- ISA front-end for Amplicon 200-series digital I/O boards. Nearly all device behavior is encoded in `dio200_isa_boards[]`: subdevice type ordering, register offsets, interrupt-source masks, and whether clock/gate or interrupt source control registers exist.
- Integration is thin: `dio200_attach()` only claims the I/O region and delegates to `amplc_dio200_common_attach()`. Study note: board-table accuracy is the main risk surface here, because runtime logic is almost entirely in the common helper.
