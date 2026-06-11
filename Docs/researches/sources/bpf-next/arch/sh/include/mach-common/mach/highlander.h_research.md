# Research: sources/bpf-next/arch/sh/include/mach-common/mach/highlander.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/highlander.h`
Board/FPGA register map for several Highlander-class boards selected by `CONFIG_SH_R7780MP`, `CONFIG_SH_R7780RP`, or `CONFIG_SH_R7785RP`. It defines FPGA MMIO addresses, board IRQ numbering (`HL_FPGA_IRQ_BASE`), and setup hooks like `highlander_plat_irq_setup()`; because the same header serves multiple boards with different maps, the config branch must match the actual platform exactly.
