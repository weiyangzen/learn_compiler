# Research: sources/bpf-next/drivers/scsi/libsas/sas_task.c

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_task.c`
Purpose: small task-status helper for SSP response IU parsing.

Important symbols/configuration:
- `sas_ssp_task_response()`: fills `task->task_status` from `struct ssp_response_iu`.
  - Sets `resp = SAS_TASK_COMPLETE`.
  - Maps `iu->datapres`:
    - `SAS_DATAPRES_NO_DATA`: use `iu->status`.
    - `SAS_DATAPRES_RESPONSE_DATA`: use `iu->resp_data[3]`.
    - `SAS_DATAPRES_SENSE_DATA`: forces `SAS_SAM_STAT_CHECK_CONDITION`, bounds/copies sense buffer, and warns if transport status is not `SAM_STAT_CHECK_CONDITION`.
    - default: conservative `CHECK_CONDITION`.

Dependencies:
- SAS protocol types from `<scsi/sas.h>` / `<scsi/libsas.h>`.
- Buffer-size constants like `SAS_STATUS_BUF_SIZE`.

Integration role:
- This is a leaf helper likely called by LLDD completion paths before `sas_end_task()` in `sas_scsi_host.c` interprets the normalized `task_status`.

Risks:
- `SAS_DATAPRES_RESPONSE_DATA` blindly trusts `resp_data[3]` as status encoding.
- Unknown `datapres` values degrade to `CHECK_CONDITION`, which is safe but may hide protocol-specific nuance.

Study notes:
- This file is intentionally narrow: it standardizes SSP completion decoding so higher layers can stay transport-agnostic.
