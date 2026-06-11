# Research: sources/bpf-next/drivers/scsi/qedf/qedf_hsi.h

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_hsi.h`
Defines the firmware/driver shared interface subset used by this driver: CQE layouts, response/error/warning payloads, command queue element structures, task states, and protocol-specific enums.

- Important symbols: `struct fcoe_cqe` and `union fcoe_cqe_info`, CQE subtype structs (`fcoe_cqe_rsp_info`, `fcoe_err_report_entry`, `fcoe_cqe_midpath_info`, `fcoe_unsolic_info`, `fcoe_warning_report_entry`, `fcoe_abts_info`), enums `fcoe_cqe_type`, `fcoe_fp_error_warning_code`, `fcoe_task_tx_state`.
- Dependencies: QED common/storage/FCoE headers for shared low-level types like `scsi_bd`, `regpair`, and task context structures.
- Integration role: consumed heavily by `qedf_io.c` and `qedf_els.c` to decode firmware completions, extract payload sizes/IDs/bitmaps, and initialize task/control structures correctly.
- Risks: this is binary-layout-critical code; field ordering, endianness annotations, and bit-mask definitions must match firmware exactly. Several comments show typos/informal wording, so code readers should trust structure layout more than prose.
- Study notes: understanding `fcoe_cqe_type` and the error/warning bitmap enum is essential before reading CQE dispatch and REC/SRR recovery logic.
