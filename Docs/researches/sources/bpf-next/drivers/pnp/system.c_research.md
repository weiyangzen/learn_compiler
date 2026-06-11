# Research: sources/bpf-next/drivers/pnp/system.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/pnp/system.c`
Purpose: PnP “system resource” driver that reserves motherboard/firmware-described resources so later allocators do not reuse them.

Important symbols/config: matches `PNP0c02` and `PNP0c01`; `reserve_resources_of_dev()` filters disabled/invalid ranges and ignores low IO ports `< 0x100`; driver flag `PNP_DRIVER_RES_DO_NOT_CHANGE` makes it reservation-only. `fs_initcall(pnp_system_init)` places registration after PCI BAR claiming but before resource assignment for uninitialized PCI devices.

Dependencies/integration: uses `pnp_get_resource()` from the PnP core and kernel resource reservation APIs. `reserve_range()` allocates a small `"pnp %s"` name string and reserves IO or MEM accordingly.

Risks/study notes: reservation failures are treated as mostly harmless because other subsystems may already reserve the same ranges; successful reservations clear `IORESOURCE_BUSY` on the returned resource, which is subtle and worth checking against wider resource-tree expectations.
