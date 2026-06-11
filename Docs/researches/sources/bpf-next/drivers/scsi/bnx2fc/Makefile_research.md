# Research: sources/bpf-next/drivers/scsi/bnx2fc/Makefile

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/Makefile`
- Purpose: builds `bnx2fc.o` when `CONFIG_SCSI_BNX2X_FCOE` is enabled.
- Important configuration: object list is split across protocol/control files: `bnx2fc_els.o`, `bnx2fc_fcoe.o`, `bnx2fc_hwi.o`, `bnx2fc_io.o`, `bnx2fc_tgt.o`, and `bnx2fc_debug.o`.
- Integration/risk/study notes: the visible subset is incomplete without `bnx2fc_io.c` and `bnx2fc_tgt.c`; headers here expose APIs consumed across those translation units.
