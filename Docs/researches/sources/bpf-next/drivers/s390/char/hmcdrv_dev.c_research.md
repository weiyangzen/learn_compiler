# Research: sources/bpf-next/drivers/s390/char/hmcdrv_dev.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/hmcdrv_dev.c`
- Purpose: misc char device `/dev/hmcdrv` that exposes HMC drive FTP as a stateful read/write/lseek interface.
- Important symbols/config: file ops `open`, `llseek`, `release`, `read`, `write`; `SEEK_END` clears the remembered FTP command; first write stores the ASCII command, subsequent reads/writes perform data transfer; retry loop on `-EBUSY`.
- Dependencies/integration: depends on `hmcdrv_ftp_startup/shutdown/cmd`, miscdevice registration, module refcounting, and userspace buffer helpers.
- Risks/study notes: interface is intentionally stateful and nonstandard; `O_RDONLY` and `O_NONBLOCK` are rejected; one open file stores command state in `private_data`, so command/data sequencing errors show up as `-EBADF`.
