# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/Makefile

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/Makefile`
- Purpose: build composition for Prestera core and PCI modules.
- Important symbols/configuration: `prestera-objs` aggregates many functional units including ACL, flower, matchall, router, span, devlink, and RX/TX; `prestera_pci.o` is built separately under `CONFIG_PRESTERA_PCI`.
- Dependencies: object list shows the architectural split between core switch logic and PCI transport.
- Integration role: the file map is a quick subsystem index for the Prestera driver.
- Risks: none directly, but it shows the visible subset is partial; many referenced symbols live in objects not shown here.
- Study notes: use this object list to locate adjacent logic when following calls from ACL/counter code into hardware or flow handling.
