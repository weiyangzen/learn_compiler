# Research: sources/bpf-next/drivers/scsi/qedf/qedf_version.h

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_version.h`
Purpose: version manifest for the FCoE driver.

Important symbols/configuration:
- `QEDF_VERSION "8.42.3.0"`
- Split numeric components: `QEDF_DRIVER_MAJOR_VER`, `...MINOR_VER`, `...REV_VER`, `...ENG_VER`.

Dependencies:
- Consumed by probe banner logging, FDMI/host attribute strings, slowpath driver version fields, module metadata.

Integration role:
- Keeps human-readable and structured version values aligned for firmware registration and transport-visible strings.

Risks:
- Manual duplication between string and numeric fields can drift.

Study notes:
- Small file, but version constants flow into both user-visible reporting and firmware handshake metadata.
