# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_dump.c

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_dump.c`
Purpose: debug-only register/scratch dump support for CSEQ/LSEQ state and received frame payloads. Important symbols are the `LSEQmCIOREGS` register table, the `PRINT_*` macro families, `asd_dump_cseq_state`, `asd_dump_lseq_state`, `asd_dump_seq_state`, and `asd_dump_frame_rcvd`; this file is effectively a hardware introspection script compiled into the driver under `ASD_DEBUG`. Dependencies are the register-definition headers and `aic94xx_sas.h` scratch/register constants, and integration is via error paths in `aic94xx_hwi.c` and trace support in `aic94xx_scb.c`. Study note/risk: this is an ABI map of sequencer-visible state, so offset drift or wrong mode assumptions would silently produce misleading diagnostics rather than build failures.
