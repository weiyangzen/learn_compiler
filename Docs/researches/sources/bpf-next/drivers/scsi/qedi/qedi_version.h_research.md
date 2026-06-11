# Research: sources/bpf-next/drivers/scsi/qedi/qedi_version.h

Source group: `group-003256-f5123d751297`
Grouped report: `Docs/researches/groups/group-003256-f5123d751297_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_version.h`
- Purpose: single-source driver version metadata.
- Important symbols:
  - `QEDI_MODULE_VERSION` string and numeric components `QEDI_DRIVER_MAJOR_VER`, `...MINOR_VER`, `...REV_VER`, `...ENG_VER`.
- Dependencies/integration:
  - Used by module metadata, slowpath driver-version reporting, and UIO version strings.
- Risks:
  - Version is duplicated in string and numeric parts, so updates must keep them consistent manually.
- Study notes:
  - This is pure build/runtime metadata, not behavior.
