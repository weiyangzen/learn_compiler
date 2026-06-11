# Research: sources/bpf-next/drivers/s390/char/sclp_pci.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_pci.c`
- Purpose: SCLP helpers for PCI adapter configure/deconfigure and error-report submission.
- Important symbols: `do_pci_configure()`, exported `sclp_pci_configure()/deconfigure()`, report validator `sclp_pci_check_report()`, and `sclp_pci_report()`.
- Dependencies/integration: gated by `SCLP_HAS_PCI_RECONFIG`; uses `struct err_notify_sccb` / report header types from `asm/sclp.h`; temporarily registers `sclp_pci_event` for `EVTYP_ERRNOTIFY_MASK`.
- Risks: `sclp_pci_report()` serializes globally with `sclp_pci_mutex`; report length/version/action are validated before send, but payload semantics are opaque to this code; response handling again reduces unexpected codes to `-EIO`.
- Study notes: error reports are synchronous from caller perspective but implemented via normal SCLP queued request plus completion wait.
