# Research: sources/bpf-next/drivers/hwmon/drivetemp.c

Source group: `group-001882-1c55d8243499`
Grouped report: `Docs/researches/groups/group-001882-1c55d8243499_research.md`

## `sources/bpf-next/drivers/hwmon/drivetemp.c`
- Purpose: hwmon interface for ATA/SATA drive temperature reporting via the SCSI layer, preferring ATA SCT temperature logs and falling back to SMART attributes 194/190.
- Important symbols: `struct drivetemp_data` stores the `scsi_device`, a sector buffer, a selected `get_temp` backend, and flags/values for optional min/max/critical limits; `drivetemp_scsi_command()` builds ATA PASS-THROUGH(16) CDBs; `drivetemp_identify_sata()` selects SCT vs SMART mode.
- Dependencies: SCSI class interface callbacks, SCSI VPD page 0x89 ATA information, ATA identify helpers, `scsi_execute_cmd()`, hwmon callback API.
- Integration role: the module registers a `class_interface`; each matching disk device gets a hwmon child bound to `dev->parent`, with visibility driven by what the drive actually exposes.
- Risks: SMART parsing is intentionally heuristic and limited to raw-byte temperature extraction; SCT is avoided for certain Toshiba model prefixes because temperature polling can trigger command timeouts/freezes; the global instantiated-device list is not visibly protected by a lock in this file.
- Study notes: current temperature reads are live, not cached; SCT mode can expose `lowest`, `highest`, `min`, `max`, `lcrit`, and `crit`, while SMART fallback only guarantees `temp1_input`.
