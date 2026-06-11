# Research: sources/bpf-next/drivers/pnp/base.h

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/base.h`
Purpose: private header shared by PnP core, protocols, parsers, and fixups. Important symbols: internal globals (`pnp_lock`, `pnp_bus_type`), option/resource structs (`pnp_option`, `pnp_resource`, `pnp_port/irq/dma/mem`), dependent-set flag packing helpers, and registration/check/add APIs used across the subsystem. Dependencies/integration: this is the interface layer between protocol-specific parsers and the generic resource manager. Risks/study notes: dependent-set metadata is densely packed into `flags`, so any out-of-tree code mutating raw bits must preserve `PNP_OPTION_*` layout.
