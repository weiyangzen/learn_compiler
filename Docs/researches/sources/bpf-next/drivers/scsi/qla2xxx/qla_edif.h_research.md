# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_edif.h

Source group: `group-003259-a3ba0a3fd46c`
Grouped report: `Docs/researches/groups/group-003259-a3ba0a3fd46c_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_edif.h`
- Purpose: private EDIF driver header defining in-kernel state, flags, and firmware-facing SA update IOCB layout.
- Important symbols:
  - `struct edif_sa_ctl`: per-SA control object holding list linkage, flags, state bits, owning `fc_port`, optional `bsg_job`, and copied `qla_sa_update_frame`.
  - Queue state: `struct pur_core` for pending ELS storage and `struct edif_dbell` for doorbell events.
  - Activity/state macros: `DBELL_ACTIVE/INACTIVE`, `EDIF_SESSION_DOWN`, `EDIF_NEGOTIATION_PENDING`, `EDIF_SESS_DELETE`, `EDIF_CAP`.
  - Firmware structure: `struct sa_update_28xx` plus completion-status and control-flag definitions (`CS_PORT_EDIF_*`, `SA_FLAG_*`, `SA_CNTL_*`).
  - Buffered ELS structures: `struct pur_ninfo`, `struct purexevent`, `struct enode`, `RX_ELS_SIZE`.
- Dependencies/configuration:
  - Assumes `struct fc_port`, `struct bsg_job`, `port_id_t`, `ELS_MAX_PAYLOAD`, and `qla_ini_mode_enabled()` are available from surrounding headers.
  - `EDIF_CAP` ties capability to module/global policy `ql2xsecenable` plus `IS_QLA28XX`.
- Integration role:
  - Supplies the internal ABI used by `qla_edif.c` and the firmware IOCB contract used when programming EDIF SA updates.
- Risks:
  - `state` bit definitions in `edif_sa_ctl` are ordinal bit numbers, not bit masks; callers must use `set_bit/test_bit` consistently.
  - Several macros encode policy in compound conditions; misuse elsewhere could easily diverge from intended session semantics.
- Study notes:
  - This header is the compact map of EDIF driver state; it is the best starting point before reading `qla_edif.c`.
