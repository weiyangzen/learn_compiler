# Research: sources/bpf-next/drivers/scsi/qedf/drv_scsi_fw_funcs.c

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/qedf/drv_scsi_fw_funcs.c`
- Purpose: small utility layer for SCSI scatter-gather firmware context setup shared by QEDF firmware task builders.
- Important symbols/config: `SCSI_NUM_SGES_IN_CACHE`, `scsi_is_slow_sgl()`, and `init_scsi_sgl_context()`.
- Dependencies: structures from `drv_scsi_fw_funcs.h` and QED storage common headers. The implementation assumes hardware supports both an external SGL address and a small cached in-context SGE array.
- Integration role: centralizes the generic SGL marshalling that `drv_fcoe_fw_funcs.c` reuses for multiple task types, keeping that file focused on FCoE-specific context fields.
- Risks: there is no explicit bounds or NULL checking; only the first four SGEs are copied into cached context, so callers must rely on firmware to chase the full external SGL correctly.
- Study notes: this is the simplest place to understand QEDF’s SGL model before reading the larger FCoE context builders.
