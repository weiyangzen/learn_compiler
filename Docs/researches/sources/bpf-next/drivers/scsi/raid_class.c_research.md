# Research: sources/bpf-next/drivers/scsi/raid_class.c

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/raid_class.c`
Purpose: transport class implementation exposing generic RAID attributes (`level`, `resync`, `state`) via sysfs-style transport containers independent of the underlying RAID implementation.

Important symbols/configuration: `struct raid_internal` wraps `raid_template`, function table, and dynamic attribute arrays; `raid_match()` currently only matches SCSI devices whose `hostt` cookie matches `raid_function_template.cookie`; macro-generated attribute show functions call optional backend getters before reading cached `struct raid_data`.

Dependencies: depends on transport class / attribute container infrastructure and SCSI device classification helpers; uses `linux/raid_class.h` types not shown here.

Integration role: backend RAID drivers call `raid_class_attach()` to register a template and later `raid_class_release()` to detach it. Runtime device instances get `raid_data` attached in `raid_setup()` and component devices are torn down in `raid_remove()`.

Risks: noisy `dev_printk(KERN_ERR, ...)` messages in normal remove paths look like debug leftovers; the design assumes backend `get_*` callbacks refresh `raid_data` side effects on `dev->parent`, which is implicit and worth verifying in consumers; only SCSI subsystem matching is implemented.

Study notes: useful as infrastructure, not a RAID engine. The visible ABI surface is the set of exposed attribute names and string mappings for RAID states/levels.
