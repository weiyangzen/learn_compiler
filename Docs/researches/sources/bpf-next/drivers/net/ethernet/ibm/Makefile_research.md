# Research: sources/bpf-next/drivers/net/ethernet/ibm/Makefile

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/Makefile`
Build dispatcher for IBM Ethernet drivers.

- Purpose: maps Kconfig symbols to objects/subdirs.
- Important symbols: `CONFIG_IBMVETH -> ibmveth.o`, `CONFIG_IBMVNIC -> ibmvnic.o`, `CONFIG_IBM_EMAC -> emac/`, `CONFIG_EHEA -> ehea/`.
- Integration role: ties the IBM subtree into the kernel build graph.
- Risks: none in logic; it is purely declarative.
- Study notes: `ehea` and `emac` are composite subdirectories, while `ibmveth`/`ibmvnic` are single objects at this level.
