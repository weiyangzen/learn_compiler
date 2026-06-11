# Research: sources/bpf-next/drivers/scsi/qedi/qedi_gbl.h

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_gbl.h`
Purpose: cross-file global declarations for the QEDI driver.

Important symbols/configuration:
- Externs for debug controls (`qedi_do_not_recover`, `qedi_io_tracing`), transport templates, QED ops, debugfs ops, sysfs groups.
- Declares major helper APIs for SQ allocation, task send/cleanup, ITT/TID mapping, error/recovery, CQE processing, ID allocation, and queue clearing.

Dependencies:
- Includes `qedi_iscsi.h`, so it sits above lower-level firmware headers and below full driver implementation.

Integration role:
- Glue header joining `qedi_main`, `qedi_iscsi`, `qedi_fw`, sysfs, and debug modules.

Risks:
- Broad global surface makes module boundaries loose; many routines can mutate shared state.

Study notes:
- Good “index” header for locating implementation files by function family.
