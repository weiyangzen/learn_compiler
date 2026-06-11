# Research: sources/bpf-next/include/linux/rio.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/rio.h`
Purpose: primary RapidIO subsystem header defining buses, devices, master ports, switches, operations, scan/enumeration interfaces, resources, DMA extensions, and topology objects. Important symbols include `struct rio_dev`, `struct rio_mport`, `struct rio_switch`, `struct rio_ops`, `struct rio_driver`, `struct rio_net`, message/doorbell structs, capability enums, and many constants describing resources and transport limits. Integration role is the core object model for RapidIO discovery, configuration-space access, messaging, doorbells, DMA, and driver binding. Risks are broad: topology state is mutable, many structs expose callback-rich contracts, and numerous fixed-size resource arrays mean consumers must stay within subsystem limits.
