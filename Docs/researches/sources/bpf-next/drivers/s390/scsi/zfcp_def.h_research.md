# Research: sources/bpf-next/drivers/s390/scsi/zfcp_def.h

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_def.h`
- Purpose: defines the driver’s shared state model: status-bit namespaces, ERP action enums, adapter/port/LUN/request structures, and a few core inline helpers.
- Important symbols/configuration: `ZFCP_COMMON_FLAGS` marks status bits propagated across adapter/port/LUN; common bits like `RUNNING`, `ERP_FAILED`, `UNBLOCKED`, `OPEN`, `ERP_INUSE` drive most recovery logic; `enum zfcp_erp_act_type` and `enum zfcp_erp_steps` are explicitly width-constrained for DBF record fields.
- Important structs: `zfcp_adapter` is the main object aggregating CCW device, QDIO, port list, ERP queues/thread, diagnostics, workqueue, stats, and mempools; `zfcp_port`, `zfcp_unit`, and `zfcp_scsi_dev` split configured target identity from live SCSI-device state; `zfcp_fsf_req` is the async command object used by FSF/QDIO.
- Dependencies: pulls in Linux block/SCSI/FC/ccw/debug headers plus local transport layers `zfcp_fsf.h`, `zfcp_fc.h`, `zfcp_qdio.h`; many later modules include this as the common vocabulary.
- Integration role: every major subsystem keys off these fields, especially `atomic_t status`, `erp_action`, `req_list`, `pool`, and `dbf`; `sdev_to_zfcp()` and `zfcp_scsi_dev_lun()` are the main adapters between SCSI midlayer objects and zfcp state.
- Risks: the same status word mixes lifecycle, link, accessibility, and ERP ownership; correctness depends on all modules respecting propagation rules and `ERP_INUSE`; adapter members like `scsi_host` and `diagnostics` are nullable during bring-up/teardown, which many call sites must guard.
- Study notes: this file is the best entry point for understanding the object graph and which fields are control-plane (`erp_*`, `events`, `scan_work`) versus data-path (`qdio`, `fsf_req_seq_no`, `pool`).
