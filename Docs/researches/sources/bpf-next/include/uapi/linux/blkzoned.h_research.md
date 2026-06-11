# Research: sources/bpf-next/include/uapi/linux/blkzoned.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/blkzoned.h`
Purpose: UAPI for zoned block device reporting and management, including zone descriptors, report structures, range operations, and ioctl definitions.

Important symbols/configuration: Zone enums `blk_zone_type`, `blk_zone_cond`, report flag enum `blk_zone_report_flags`, fixed-size zone descriptor `struct blk_zone`, flexible report container `struct blk_zone_report`, range struct `blk_zone_range`, and ioctls `BLKREPORTZONE`, `BLKREPORTZONEV2`, `BLKRESETZONE`, `BLKOPENZONE`, `BLKCLOSEZONE`, `BLKFINISHZONE`, `BLKGETZONESZ`, `BLKGETNRZONES`.

Dependencies/integration: Includes types and ioctl headers. This is a binary control API for zoned block device aware tools, with `blk_zone` sized to 64 bytes to match external standards and future extensibility.

Risks: End users must distinguish deprecated `BLKREPORTZONE` from `BLKREPORTZONEV2`. The header contains self-alias macros like `#define BLK_ZONE_COND_ACTIVE BLK_ZONE_COND_ACTIVE` and `#define BLK_ZONE_REP_CACHED BLK_ZONE_REP_CACHED`, likely for preprocessor visibility, which look odd but are deliberate. Flexible-array report allocation must match `nr_zones`.

Study notes: Comments are unusually rich here and encode semantic rules: 512-byte sector units are always used, cached reports may collapse several concrete states into `BLK_ZONE_COND_ACTIVE`, and zone-operation ranges must be zone-aligned.
