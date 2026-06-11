# Research: sources/bpf-next/drivers/s390/char/sclp_ftp.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_ftp.h`
- Purpose: private API for the SCLP FTP backend.
- Important symbols: `sclp_ftp_startup()`, `sclp_ftp_shutdown()`, `sclp_ftp_cmd()`.
- Dependencies/integration: depends on `hmcdrv_ftp.h` command spec; comment explicitly states calls are not reentrant.
- Risks/study notes: exclusivity is contractual, not enforced in this layer.
