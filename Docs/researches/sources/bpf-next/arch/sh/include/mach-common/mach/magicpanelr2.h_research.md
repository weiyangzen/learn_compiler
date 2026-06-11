# Research: sources/bpf-next/arch/sh/include/mach-common/mach/magicpanelr2.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/magicpanelr2.h`
Magic Panel R2 board register map plus convenience bit-set/clear macros over raw MMIO. It exposes BSC, USB/clock, INTC, and MTD-related addresses and aliases `PA_LED` to `PORT_PADR`; risks are typical of register-heavy headers: no type safety, read-modify-write races, and reliance on exact board wiring.
