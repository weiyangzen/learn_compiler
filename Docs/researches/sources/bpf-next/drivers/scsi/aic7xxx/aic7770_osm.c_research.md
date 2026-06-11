# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7770_osm.c

Source group: `group-003172-b3b13674a588`
Grouped report: `Docs/researches/groups/group-003172-b3b13674a588_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7770_osm.c`
Purpose: Linux OS-specific attachment glue for `aic7770`-class EISA controllers.

Important symbols/configuration: `aic7770_map_registers()` reserves I/O space; `aic7770_map_int()` requests IRQ and records it in platform data; `aic7770_probe()` allocates an `ahc_softc`, calls `aic7770_config()`, and registers the SCSI host; `aic7770_driver` exposes the EISA match table.

Dependencies: Linux device/EISA APIs plus the shared `aic7xxx` Linux/core layers (`ahc_alloc`, `ahc_linux_register_host`, `ahc_free`, `ahc_linux_isr`).

Integration role: this file is the bridge from Linux EISA enumeration to the common `aic7xxx` controller core. It does not implement SCSI logic; it wires platform resources and lifecycle.

Risks: cleanup relies heavily on core helpers (`ahc_free`) to release resources acquired here. There is also a visible small leak risk if `kstrdup()` succeeds and `ahc_alloc()` fails before ownership of `name` is transferred.

Study notes: read this after `aic7770.c`; it is thin glue, and its main value is showing how the shared `ahc_softc` is instantiated on Linux.
