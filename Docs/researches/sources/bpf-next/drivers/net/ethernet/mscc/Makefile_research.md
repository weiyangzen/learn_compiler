# Research: sources/bpf-next/drivers/net/ethernet/mscc/Makefile

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/Makefile`
- Purpose: object composition for the Ocelot switch library and driver.
- Important symbols/configuration: `mscc_ocelot_switch_lib.o` aggregates the core support files (`ocelot.o`, `ocelot_vcap.o`, PTP/stats/policing/devlink pieces, etc.); `mscc_ocelot.o` aggregates the actual driver-side files (`ocelot_fdma.o`, `ocelot_net.o`, `ocelot_vsc7514.o`); `ocelot_mrp.o` is conditional on `CONFIG_BRIDGE_MRP`.
- Dependencies: mirrors the Kconfig split between `MSCC_OCELOT_SWITCH_LIB` and `MSCC_OCELOT_SWITCH`.
- Integration role: confirms that `ocelot.c` is one core piece of a larger library rather than the full driver.
- Risks: symbol/export boundaries matter because the library is shared across multiple consumers.
- Study notes: use this file to see which adjacent source files likely implement the prototypes/exported helpers referenced by `ocelot.c`.
