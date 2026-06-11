# Research: sources/bpf-next/drivers/s390/char/sclp_ftp.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_ftp.c`
- Purpose: LPAR/KVM-side HMC FTP transport implemented over SCLP diagnostic-test event type 7.
- Important symbols: global completions `sclp_ftp_rx_complete`, async rx state (`sclp_ftp_ldflg`, `sclp_ftp_fsize`, `sclp_ftp_length`), tx/rx callbacks, `sclp_ftp_et7()`, exported `sclp_ftp_cmd()`, and listener `sclp_ftp_event`.
- Dependencies/integration: consumes `hmcdrv_ftp_cmdspec`, `sclp_diag.h` structures/constants, and the SCLP core registration/request APIs; selected by `hmcdrv_ftp_startup()` on non-VM systems.
- Risks: explicitly non-reentrant and relies on caller-side exclusion; transmit completion only means request acceptance, while actual transfer completion comes from a later ET7 receive event; response mapping collapses many failures to `-EIO`.
- Study notes: request buffer addresses are passed as physical addresses with `_ASCE_REAL_SPACE`; filename copy uses `strscpy()` and rejects overlong identifiers.
