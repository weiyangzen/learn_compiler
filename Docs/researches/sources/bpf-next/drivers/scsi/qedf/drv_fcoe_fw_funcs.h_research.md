# Research: sources/bpf-next/drivers/scsi/qedf/drv_fcoe_fw_funcs.h

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/qedf/drv_fcoe_fw_funcs.h`
- Purpose: public interface for the QEDF FCoE firmware helper layer.
- Important symbols/config: `struct fcoe_task_params` and prototypes for the five `init_initiator_*_fcoe_task()` helpers.
- Dependencies: `drv_scsi_fw_funcs.h`, `qedf_hsi.h`, and QED interface headers. The struct exposes both generic transport parameters and output pointers (`context`, `sqe`) that must already be allocated by the caller.
- Integration role: defines the boundary between higher-level QEDF command logic and the low-level firmware-context builders implemented in `drv_fcoe_fw_funcs.c`.
- Risks: parameter semantics are mostly documented in comments, not enforced in types; `task_type`, buffer sizes, and RSS/cid/itid values must already be coherent when passed in.
- Study notes: read this with the `.c` file to understand which fields are caller-owned inputs versus populated outputs; it is effectively a mini-API for firmware task construction.
