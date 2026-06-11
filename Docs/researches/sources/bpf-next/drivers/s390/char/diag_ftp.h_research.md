# Research: sources/bpf-next/drivers/s390/char/diag_ftp.h

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/diag_ftp.h`
- Purpose: public internal header for the DIAG-based FTP backend.
- Important symbols/config: prototypes `diag_ftp_startup`, `diag_ftp_shutdown`, `diag_ftp_cmd`.
- Dependencies/integration: consumed by the HMC drive stack as one transport backend; header comment explicitly documents non-reentrancy.
- Risks/study notes: callers must serialize access themselves.
