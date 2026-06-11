# Research: sources/bpf-next/drivers/net/dsa/ocelot/Makefile

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/ocelot/Makefile`
- Purpose: maps Kconfig symbols to object composition.
- Important symbols/configuration:
  - Shared library: `mscc_felix_dsa_lib-objs := felix.o`
  - Drivers: `mscc_felix-objs := felix_vsc9959.o`, `mscc_ocelot_ext-objs := ocelot_ext.o`, `mscc_seville-objs := seville_vsc9953.o`
- Dependencies:
  - Relies directly on the Kconfig symbols defined in the same directory.
- Integration role:
  - Confirms that `felix.c` is a reusable DSA front-end linked into multiple concrete switch drivers.
- Risks:
  - None in logic; the main study value is architectural: this file proves the split between shared control plane and chip-specific transport/hardware description.
- Study notes:
  - `seville_vsc9953.o` is referenced but not present in the prompt, so any Seville-specific behavior is out of scope here.
