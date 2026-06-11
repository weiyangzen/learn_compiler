# Research: sources/bpf-next/drivers/s390/scsi/zfcp_dbf.h

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_dbf.h`
- Purpose: declares the zfcp debug-feature record formats and small inline helpers that decide when and how HBA/SCSI/ERP/SAN events are traced.
- Important symbols/configuration: fixed tag width `ZFCP_DBF_TAG_LEN == 7`; invalid sentinels for WWPN/LUN; packed record types `zfcp_dbf_rec`, `zfcp_dbf_san`, `zfcp_dbf_hba`, `zfcp_dbf_scsi`, `zfcp_dbf_pay`; central per-adapter trace object `struct zfcp_dbf`.
- Dependencies: depends on FC/FCP wire structs from `<scsi/fc/fc_fcp.h>` and on driver state/types from `zfcp_ext.h`, `zfcp_fsf.h`, `zfcp_def.h`; inline helpers call externally implemented trace writers such as `zfcp_dbf_hba_fsf_res()` and `zfcp_dbf_scsi_common()`.
- Integration role: this header is the trace ABI for the rest of the driver; ERP, FSF completion, task management, and SAN/ELS paths encode their state into these packed buffers before `zfcp_dbf.c` publishes them.
- Risks: packed layouts make field width/comments effectively ABI-sensitive; `zfcp_dbf_hba_fsf_resp_suppress()` intentionally down-levels benign FCP residual-underrun responses, so “missing” traces can be by design; `_zfcp_dbf_scsi()` retrieves the adapter through `hostdata[0]`, so trace helpers assume SCSI host wiring is already initialized.
- Study notes: the inline classification in `zfcp_dbf_hba_fsf_response()` is a useful map of FSF completion severity (`fs_rerr`, `fs_perr`, `fs_ferr`, `fs_open`, `fs_qtcb`, `fs_norm`); to understand actual formatting and debug areas, the companion implementation is `zfcp_dbf.c`, not shown here.
