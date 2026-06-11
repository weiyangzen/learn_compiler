# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_logmsg.h

Source group: `group-003227-f018fe94f249`
Grouped report: `Docs/researches/groups/group-003227-f018fe94f249_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_logmsg.h`
- Purpose: centralizes lpfc logging categories and the driver’s printk wrappers/macros.
- Important symbols/configuration: `LOG_*` bitmasks gate subsystems like ELS, discovery, mailbox, FCP/NVME, congestion, encryption, and `LOG_TRACE_EVENT`; `LOG_ALL_MSG` is `0x7fffffff`, so it excludes the top-bit trace-dump flag.
- Important macros: `lpfc_vlog_msg`, `lpfc_log_msg`, `lpfc_printf_vlog`, and `lpfc_printf_log` choose between immediate `dev_printk()` output and deferred debug buffering via `lpfc_dbg_print()`. Severity is inferred from `level[1]`, so `<= '5'` or `<= '3'` forces output even when verbose masks are off.
- Dependencies/integration: assumes `struct lpfc_hba`/`lpfc_vport` members like `cfg_log_verbose`, `phba`, `pcidev`, `brd_no`, and `vpi`; `LOG_TRACE_EVENT` can trigger `lpfc_dmp_dbg()` before printing.
- Risks/study notes: the API is macro-heavy and stringly typed; correctness depends on callers passing kernel log-level strings in the expected format. The fallback path in `lpfc_printf_*` means “not printed” may still land in the internal debug log.
