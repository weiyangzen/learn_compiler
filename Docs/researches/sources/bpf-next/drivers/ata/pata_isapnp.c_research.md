# Research: sources/bpf-next/drivers/ata/pata_isapnp.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_isapnp.c`
Minimal ISA PnP PATA driver that exposes one legacy PIO-only ATA port from `PNP0600` devices.

- Important symbols: two port-op sets differ only in whether `lost_interrupt` polling is allowed; `isapnp_noalt_port_ops` disables that fallback when no alternate-status port exists.
- Probe/init: `isapnp_init_one()` validates PnP port resources, optionally wires an IRQ/interrupt handler, maps cmd and optional ctl ports with `devm_ioport_map()`, sets `ATA_PIO0`, and activates with either `ata_sff_interrupt` or no IRQ handler.
- Integration role: pure legacy glue from ISA PnP enumeration into libata SFF core; no custom timing, DMA, or reset logic.
- Risks/study notes: assumes non-shared IRQ and PIO-only hardware; the driver description explicitly frames it as basic legacy compatibility, not performance tuning.
