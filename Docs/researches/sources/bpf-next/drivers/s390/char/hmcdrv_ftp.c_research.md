# Research: sources/bpf-next/drivers/s390/char/hmcdrv_ftp.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/hmcdrv_ftp.c`
- Purpose: front-end for HMC drive FTP commands; parses textual commands, selects machine-specific transport (`diag_ftp_*` on z/VM, `sclp_ftp_*` on LPAR/KVM), and routes transfers through `hmcdrv_cache_cmd()`.
- Important symbols: `struct hmcdrv_ftp_ops`, `hmcdrv_ftp_cmd_getid()` CRC16-based command dispatch table, `hmcdrv_ftp_parse()`, `hmcdrv_ftp_do()`, `hmcdrv_ftp_startup()/shutdown()`, `hmcdrv_ftp_probe()`, `hmcdrv_ftp_cmd()`.
- Dependencies/integration: depends on `hmcdrv_ftp.h` command ABI, `hmcdrv_cache.h` for cached transfer execution, `sclp_ftp.h` / `diag_ftp.h` backends, and `machine_is_vm/lpar/kvm()` for backend selection.
- Risks: command lookup relies on fixed CRC/table ordering and a prime-sized table; parser edits the input buffer in place and accepts the remainder of the line as filename; `shutdown()` blindly decrements `hmcdrv_ftp_refcnt`; user-supplied `len` drives page-order allocation in `hmcdrv_ftp_cmd()`.
- Study notes: probe path issues a `NOOP` transfer with an empty filename to detect service availability; read-style commands copy kernel buffer to user, write-style commands copy from user first.
