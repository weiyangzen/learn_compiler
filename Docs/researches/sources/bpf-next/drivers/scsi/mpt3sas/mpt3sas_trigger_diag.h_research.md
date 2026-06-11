# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.h

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.h`
- Purpose: defines the binary trigger configuration and trigger-event payload formats shared inside the driver and exposed through driver interfaces such as sysfs/binary blobs.
- Important symbols: trigger-type IDs (`MPT3SAS_TRIGGER_*`), file-name constants (`diag_trigger_*`), master-trigger bitmask flags, and the configuration structs `SL_WH_*_TRIGGERS_T` plus `SL_WH_TRIGGERS_EVENT_DATA_T`.
- Dependencies: includes only basic kernel types plus mixed legacy integer aliases like `U8`; the actual producer/consumer logic lives in `mpt3sas_trigger_diag.c`.
- Integration role: this is effectively the trigger ABI header for the driver’s diagnostic configuration and fired-event payloads.
- Risks: layout is ABI-relevant but not marked `__packed`; correctness relies on the natural layout matching what the rest of the driver and tooling expect. The header mixes `uint*_t` and `U8`, so callers need the exact same type environment.
- Study notes: `NUM_VALID_ENTRIES` is 20 across event/SCSI/MPI trigger tables, matching the persistent-page limits in `mpt3sas_trigger_pages.h`.
