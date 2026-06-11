# Research: sources/bpf-next/drivers/s390/scsi/zfcp_diag.h

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_diag.h`
- Purpose: declares the diagnostics cache structures and the small API used to maintain and refresh them.
- Important symbols/configuration: `struct zfcp_diag_header` wraps a spinlock, `updating`/`incomplete` bitfields, a jiffies timestamp, and an untyped backing buffer; `struct zfcp_diag_adapter` currently caches `fsf_qtcb_bottom_port` and `fsf_qtcb_bottom_config`.
- Dependencies: includes `zfcp_fsf.h` for the cached QTCB-bottom types and `zfcp_def.h` for adapter access; its APIs are implemented in `zfcp_diag.c`.
- Integration role: gives the rest of the driver a stable place to store the most recent Exchange Config Data and Exchange Port Data without reissuing those commands on every consumer access.
- Risks: the cache buffers are raw FSF layout copies, so any consumer must interpret them according to the exact definitions in `zfcp_fsf.h`; `buffer` is typeless and sized separately, so misuse outside these known wrappers would be easy.
- Study notes: `zfcp_diag_support_sfp()` is a thin feature-flag test (`FSF_FEATURE_REPORT_SFP_DATA`) and indicates this cache is also part of hardware-reporting/sysfs style functionality, not just ERP.
