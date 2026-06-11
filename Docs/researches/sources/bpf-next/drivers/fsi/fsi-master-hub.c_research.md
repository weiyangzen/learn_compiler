# Research: sources/bpf-next/drivers/fsi/fsi-master-hub.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-master-hub.c`
- Purpose: FSI master driver for downstream hub engines discovered as FSI devices, extending topology by exposing more links behind an upstream FSI slave.
- Important symbols: `fsi_master_hub` stores `upstream`, `addr`, and `size`; read/write callbacks forward through `fsi_slave_read/write` into the hub engine’s address window; `hub_master_init()` programs master registers on the upstream device.
- Dependencies/integration: plugs into the FSI bus as an `fsi_driver` matching `engine_type = 0x1c`; claims a slave address range with `fsi_slave_claim_range()`, then registers a nested `fsi_master`.
- Risks: range claiming is only nominal because the core’s claim API does not enforce overlaps. Probe initializes the hub before checking `hub_master_init()`’s return value, so failure handling is thin.
- Study notes: this file demonstrates how FSI topology can recurse: a discovered engine becomes another master that the core then scans like a primary transport.
