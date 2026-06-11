# Research: sources/bpf-next/drivers/scsi/qedf/drv_fcoe_fw_funcs.c

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/qedf/drv_fcoe_fw_funcs.c`
- Purpose: initializes firmware-facing FCoE task contexts and send-queue entries for initiator read/write, unsolicited midpath, abort, cleanup, and sequence-recovery operations.
- Important symbols/config: `init_common_sqe`; `init_initiator_rw_fcoe_task`; `init_initiator_midpath_unsolicited_fcoe_task`; `init_initiator_abort_fcoe_task`; `init_initiator_cleanup_fcoe_task`; `init_initiator_sequence_recovery_fcoe_task`; constant `FCOE_RX_ID`.
- Dependencies: HSI/layout types from `qedf_hsi.h` and QED common headers, plus SCSI SGL helpers from `drv_scsi_fw_funcs.h`. Most writes are via `cpu_to_le*()` and `SET_FIELD()` into storm context structs.
- Integration role: this is the driver-to-firmware marshalling layer: it converts generic task parameters into exact context memory and WQE flags expected by the QED FCoE offload engine.
- Risks: no argument validation is visible; correctness depends on exact bitfield placement, endian conversion, and firmware interpretation. The functions preserve only `ystorm_ag_context.byte0` across `memset()`, so callers depend on that single retained field being enough.
- Study notes: compare read/write and midpath initializers side by side to see which storm owns Tx vs Rx SGL state; `slow_sgl` selection is delegated to `drv_scsi_fw_funcs.c`.
