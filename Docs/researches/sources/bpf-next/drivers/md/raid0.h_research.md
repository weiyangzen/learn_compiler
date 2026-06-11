# Research: sources/bpf-next/drivers/md/raid0.h

Source group: `group-002095-6c1f7d4a716a`
Grouped report: `Docs/researches/groups/group-002095-6c1f7d4a716a_research.md`

## `sources/bpf-next/drivers/md/raid0.h`
- Purpose: private RAID0 metadata definitions shared by the implementation.
- Important symbols/configuration: `struct strip_zone` stores per-zone logical end, per-device starting offset, device count, and `disk_shift`; `enum r0layout` defines the two supported multizone layouts and documents the historical Linux 3.14 layout change; `struct r0conf` owns the zone array, flattened `devlist`, zone count, and chosen layout.
- Dependencies: depends on kernel `sector_t` and `struct md_rdev`/MD-private usage from includers; it is consumed directly by `raid0.c`.
- Integration role: `r0conf` is the `mddev->private` payload for RAID0, and its layout governs bio remapping, discard decomposition, zone dumping, and takeover-created geometry.
- Risks: the flattened `devlist` indexing scheme depends on consistent `zone_index * raid_disks + disk_index` arithmetic; `disk_shift` is only meaningful for the original multizone layout; layout values are compatibility-sensitive because on-disk arrays may need old/new mapping preserved exactly.
- Study notes: read this header first before `create_strip_zones()` and `map_sector()`; most of RAID0’s complexity is encoded in how `strip_zone` and `layout` interact.
