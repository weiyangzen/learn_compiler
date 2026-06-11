# Research: sources/bpf-next/drivers/s390/block/Kconfig

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/s390/block/Kconfig`
Purpose: Kconfig menu for S/390 block drivers, chiefly DASD, DCSSBLK, and SCM block.

Important symbols/configuration:
- `DCSSBLK`: modular by default, depends on `ZONE_DEVICE`, selects `FS_DAX`.
- `DASD`: default `y`, depends on `CCW && BLOCK`.
- DASD feature flags: `DASD_PROFILE`, `DASD_ECKD`, `DASD_FBA`, `DASD_DIAG`, `DASD_EER`.
- `SCM_BLOCK`: modular by default, depends on `EADM_SCH && SCM_BUS`.

Dependencies:
- S/390 architecture and CCW/block infrastructure.

Integration role:
- Governs which S/390 block driver objects are built and which optional DASD capabilities appear in `dasd.c`.

Risks:
- Several options default to built-in on S/390, so disabling pieces may expose rarely tested combinations.

Study notes:
- `DASD_EER` is a `bool` that conditionally appends code into the main DASD object, not a separate module.
