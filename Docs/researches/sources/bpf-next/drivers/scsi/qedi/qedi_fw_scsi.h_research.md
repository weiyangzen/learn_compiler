# Research: sources/bpf-next/drivers/scsi/qedi/qedi_fw_scsi.h

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw_scsi.h`
Purpose: shared parameter types for SGL and DIF metadata passed into firmware task builders.

Important symbols/configuration:
- `struct scsi_sgl_task_params`: SGL pointer, DMA address, total size, SGE count, `small_mid_sge` hint.
- `struct scsi_dif_task_params`: extensive DIF/T10 PI configuration, including tags, masks, guard/protection types, host/network placement, validation/forwarding knobs.
- `struct scsi_initiator_cmd_params`: extended CDB SGE and sense buffer DMA address.

Dependencies:
- Uses HSI types like `struct scsi_sge` and `struct regpair`.

Integration role:
- Encapsulates the firmware-facing metadata that `qedi_fw_api.c` needs without exposing higher-level libiscsi or SCSI objects.

Risks:
- DIF parameter combinations are subtle; callers must set mutually coherent flags.

Study notes:
- Most normal I/O likely uses only `scsi_sgl_task_params`; DIF fields matter for integrity-enabled paths.
