# Research: sources/bpf-next/drivers/s390/char/sclp_diag.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_diag.h`
- Purpose: structure and constant definitions for SCLP Diagnostic Test FTP event type 7.
- Important symbols: `SCLP_DIAG_FTP_*` result/load flags, route/PCX constants, `SCLP_DIAG_FTP_EVBUF_LEN`, and packed structs `sclp_diag_ftp`, `sclp_diag_evbuf`, `sclp_diag_sccb`.
- Dependencies/integration: used by `sclp_ftp.c` to build and parse FTP event buffers.
- Risks/study notes: filename field is a fixed 256-byte packed array even though higher-level HMC code limits filenames to `HMCDRV_FTP_FIDENT_MAX`; semantics of `ldflg` drive errno mapping in the transport layer.
