# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_device.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_device.h`
Purpose: declarations for the remote-device state machine and related helpers.

Important symbols/configuration: exposes state handlers and helpers such as `efc_node_init_device`, `efc_process_prli_payload`, `efc_d_send_prli_rsp`, and all `__efc_d_*` states.

Dependencies/integration: included by `efc.h`; consumed wherever node state transitions are initiated.

Risks/study notes: include guard name uses `__EFCT_DEVICE_H__`, which is slightly inconsistent with filename/module naming but harmless if unique. This header is mostly a map of the device-state surface.
