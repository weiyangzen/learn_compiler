# Research: sources/bpf-next/drivers/scsi/qedf/drv_scsi_fw_funcs.h

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/qedf/drv_scsi_fw_funcs.h`
- Purpose: shared declarations for SCSI firmware-helper data structures used by QEDF.
- Important symbols/config: `struct scsi_sgl_task_params`, `struct scsi_dif_task_params`, `struct scsi_initiator_cmd_params`, and prototypes for `scsi_is_slow_sgl()` / `init_scsi_sgl_context()`.
- Dependencies: QED HSI/common storage headers define the low-level `scsi_sge`, `scsi_sgl_params`, `scsi_cached_sges`, and `regpair` types consumed here.
- Integration role: supplies the normalized input format that higher-level QEDF code passes into both generic SGL setup and FCoE-specific task initialization.
- Risks: many booleans encode subtle DIF/offload behavior with no helper-side validation visible here; misuse would silently produce bad firmware context rather than obvious C-level failures.
- Study notes: most of the interesting ABI surface is in the struct field meanings, especially `small_mid_sge` and the DIF flags, which hint at capabilities used elsewhere in QEDF not shown in this subset.
