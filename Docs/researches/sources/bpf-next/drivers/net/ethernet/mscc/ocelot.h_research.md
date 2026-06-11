# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot.h

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot.h`
- Purpose: local Ocelot library header declaring helper types, small inline utilities, and cross-file APIs used by the switch library/driver split.
- Important symbols/configuration: constants like `OCELOT_STANDALONE_PVID`, `OCELOT_BUFFER_CELL_SZ`, `OCELOT_PTP_QUEUE_SZ`; helper structs `ocelot_port_tc`, `ocelot_port_private`, `ocelot_pgid`, `ocelot_multicast`; inline `ocelot_reg_to_target_addr` decodes logical register IDs into target/address pairs; prototypes expose MACT, trap, port probing, stats, MM, devlink, and queueing helpers.
- Dependencies: pulls in the SoC register namespaces, phylink, regmap, and the generic `soc/mscc/ocelot.h` definitions that likely contain the main `struct ocelot` and `struct ocelot_port`.
- Integration role: glue header between the generic SoC definitions and this driver’s library implementation. It defines the private extensions and exported internal APIs that other Ocelot source files rely on.
- Risks: the visible types here are list- and refcount-backed shared state for multicast PGIDs and per-port private data; misuse across files would impact hardware table consistency. Many important structures are only forward-used via prototypes, so this header is a dependency concentrator.
- Study notes: read this after `ocelot.c` to understand which concepts are locally owned by the library versus inherited from `soc/mscc/ocelot.h`.
