# Research: sources/bpf-next/drivers/s390/char/diag_ftp.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/diag_ftp.c`
- Purpose: implements z/VM DIAGNOSE `0x2C4`-based HMC/SE FTP services with async external-interrupt completion.
- Important symbols/config: packed parameter block `struct diag_ftp_ldfpl`; `diag_ftp_2c4`; `diag_ftp_cmd`; external IRQ handler `diag_ftp_handler`; startup/shutdown registration.
- Dependencies/integration: uses inline s390 `diag` assembly, external IRQ registration, DMA/real addresses, completions, and higher-level `hmcdrv_ftp` command specs.
- Risks/study notes: file-level state (`diag_ftp_rx_complete`, `diag_ftp_subcode`) makes the implementation non-reentrant by construction; transfer wait is unconditional with no cancel/timeout path once started.
