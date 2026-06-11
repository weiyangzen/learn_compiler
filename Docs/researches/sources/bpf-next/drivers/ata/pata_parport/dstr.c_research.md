# Research: sources/bpf-next/drivers/ata/pata_parport/dstr.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/dstr.c`
DataStor EP2000 protocol backend with nibble, byte, and EPP data paths. Important parts are the `CCP()` connect/disconnect sequence, per-mode register I/O in `dstr_read_regr()`/`dstr_write_regr()`, and block transfer callbacks using `P1`/`P2`/`P3` macros. Dependencies are the raw parallel-port access helpers from `pata_parport.h` and the shared parport/libata bridge. Risks/study notes: almost all behavior is encoded as literal handshake sequences, so maintainability depends on preserving these exact toggles; no self-describing register model exists here.
