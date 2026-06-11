# Research: sources/bpf-next/drivers/scsi/qedi/qedi_fw_api.c

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw_api.c`
Purpose: low-level firmware task-context/WQE construction library. It converts host-side task parameters into on-device task contexts and SQEs for reads/writes, midpath control PDUs, DIF, and cleanup.

Important symbols/configuration:
- Core helpers: `init_scsi_sgl_context`, `calc_rw_task_size`, `init_dif_context_flags`, `init_sqe`, `init_default_iscsi_task`, `init_ustorm_task_contexts`, `init_rtdif_task_context`, `set_local_completion_context`.
- Public builders: `init_initiator_rw_iscsi_task`, `init_initiator_login_request_task`, `init_initiator_nop_out_task`, `init_initiator_logout_request_task`, `init_initiator_tmf_request_task`, `init_initiator_text_request_task`, `init_cleanup_task`.
- Slow-SGL heuristic: `scsi_is_slow_sgl()` using `SCSI_NUM_SGES_SLOW_SGL_THR` and `small_mid_sge`.

Dependencies:
- Depends on QED/QEDI hardware interface structs in `qedi_hsi.h`, `qedi_fw_iscsi.h`, `qedi_fw_scsi.h`, and endianness macros/bitfield helpers from QED headers.

Integration role:
- Pure formatter layer beneath `qedi_fw.c`: callers populate abstract task parameters, then these routines stamp firmware-consumable contexts and WQEs.

Risks:
- This code is ABI-sensitive: field packing, endian conversion, and flag bits must exactly match firmware expectations.
- Bugs here would be silent and systemic because every task type funnels through these builders.

Study notes:
- `init_default_iscsi_task()` seeds common context fields; task-type-specific builders then overlay transport, SGL, and DIF details.
- Distinguish context consumers: ystorm/mstorm/ustorm/rdif/tdif are different firmware engines/contexts, so field placement matters.
