# Research: sources/bpf-next/arch/sh/include/mach-common/mach/r2d.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/r2d.h`
RTS7751R2D board register/IRQ map, including FPGA control registers, board-reset ports, external device base addresses, and demux/setup prototypes. It defines a synthetic FPGA IRQ range (`R2D_FPGA_IRQ_BASE`) and names each line; study notes: board revisions share many addresses but differ in some control registers, so call sites must know which variant they run on.
