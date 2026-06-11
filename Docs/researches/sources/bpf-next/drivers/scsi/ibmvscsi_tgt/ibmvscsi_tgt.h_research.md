# Research: sources/bpf-next/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.h

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.h`
- Purpose: target-side protocol, state, and wrapper definitions.
- Important symbols/config: queue limits (`MAX_CMD_Q_PAGES`, `CRQ_PER_PAGE`, `MAX_H_COPY_RDMA`), transport enums (`srp_valid`, `srp_format`, `srp_trans_event` come from `libsrp.h`; this file adds state/flag bitmasks like `WAIT_CONNECTION`, `SRP_PROCESSING`, `ERR_DISCONNECT_RECONNECT`, `PROCESSING_MAD`, `RESPONSE_Q_DOWN`), command/session objects (`struct ibmvscsis_cmd`, `struct ibmvscsis_tport`, `struct scsi_info`), and hypervisor-call macros.
- Dependencies: `libsrp.h`, VIO/SRP protocol structs, target-core `se_cmd`/session types, hrtimer/workqueue primitives.
- Integration role: `struct scsi_info` is the target driver’s master object, bundling CRQ state, response timing, transport-core objects, device metadata, and the disconnect bookkeeping that the `.c` file mutates under `intr_lock`.
- Risks: state and policy are encoded mostly as bitfields/macros, so invalid combinations are easy to create; `TARGET_STOP()` and `PRESERVE_FLAG_FIELDS` are key to understanding why some paths stop consuming CRQ entries but preserve suspend-related flags; the hypercall wrapper macros hard-code ABI argument placement and are effectively part of the driver ABI surface.
