# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_version.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_version.h`
- Purpose: central driver version definition for qla2xxx.
- Important symbols/config: string `QLA2XXX_VERSION` and split numeric components `QLA_DRIVER_MAJOR_VER`, `...MINOR...`, `...PATCH...`, `...BETA...`.
- Dependencies: none beyond preprocessor consumers.
- Integration role: consumed by code that reports or embeds the driver version, including firmware-dump metadata generation.
- Risks: manual duplication between string and numeric fields can drift if not updated together.
- Study notes: check callers that parse the version string; `qla27xx_driver_info()` expects a `a.b.c.d` format.
