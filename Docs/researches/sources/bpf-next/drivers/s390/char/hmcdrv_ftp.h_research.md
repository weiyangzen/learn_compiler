# Research: sources/bpf-next/drivers/s390/char/hmcdrv_ftp.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/hmcdrv_ftp.h`
- Purpose: public interface for HMC drive FTP services.
- Important symbols: `HMCDRV_FTP_FIDENT_MAX`, `enum hmcdrv_ftp_cmdid`, and `struct hmcdrv_ftp_cmdspec` carrying command id, offset, filename, aligned kernel buffer, and transfer length.
- Dependencies/integration: shared by `hmcdrv_ftp.c` and transport backends such as `sclp_ftp.c`; prototypes expose startup/probe/do/cmd entry points.
- Risks/study notes: header documents filename as ASCII and buffer as kernel-space/4K-aligned, but length/path validation is implemented in callers/backend code rather than enforced here.
