# Research: sources/bpf-next/drivers/scsi/hptiop.h

Source group: `group-003207-09104e54825d`
Grouped report: `Docs/researches/groups/group-003207-09104e54825d_research.md`

## `sources/bpf-next/drivers/scsi/hptiop.h`
Purpose: hardware/protocol definition header for the HighPoint `hptiop` driver. It declares MMIO register blocks for three controller families, firmware message/request formats, request bookkeeping structures, controller state, and the adapter-ops vtable consumed by `hptiop.c`.

Important symbols/configuration:
- MMIO register layouts: `struct hpt_iopmu_itl`, `struct hpt_iopmu_mv`, `struct hpt_iopmv_regs`, `struct hpt_iopmu_mvfrey`, plus queue/doorbell/interrupt constants.
- Firmware messaging and request ABI: `enum hpt_iopmu_message`, `struct hpt_iop_request_header`, request/result enums, `hpt_iop_request_get_config`, `hpt_iop_request_set_config`, `hpt_iop_request_scsi_command`, `hpt_iop_request_ioctl_command`.
- SG and request bookkeeping: `struct hpt_iopsg`, `struct hptiop_request`, `struct hpt_cmd_priv`, `HPT_SCP()`.
- Runtime controller model: `struct hptiop_hba` stores family-specific unions, host/PCI pointers, firmware capabilities, request pool metadata, DMA allocation tracking, and reset/ioctl waitqueues.
- Abstraction boundary: `struct hptiop_adapter_ops` defines the per-family implementation surface used everywhere in `hptiop.c`.

Dependencies:
- This header expects standard kernel types/macros (`__le32`, `dma_addr_t`, `wait_queue_head_t`, `atomic_t`, `struct Scsi_Host`, `struct scsi_cmnd`, `struct pci_dev`) to be available from includers.
- It is self-contained for driver-specific protocol definitions.

Integration role:
- `hptiop.c` is built almost entirely around these types. In particular, `hptiop_hba` and `hptiop_adapter_ops` are the driver’s core architectural seam.
- Request/response structure sizes and bit encodings here define the firmware ABI that the C implementation must honor exactly.

Risks:
- `#pragma pack(1)` on MVFREY register/queue structs makes layout exact but raises portability sensitivity.
- `req_shifted_phy` stores DMA address shifted right by 5; callers must consistently reconstruct/encode addresses per-family.
- Many constants overload bit positions differently between families (`IOPMU_QUEUE_*`, `MVIOP_*`), so cross-family code reuse must stay disciplined.
- `dprintk` compiles to nothing by default, which reduces observability when debugging protocol issues.

Study notes:
- Read this header before `hptiop.c`; it explains nearly all “magic numbers” and queue tag manipulations there.
- The family union inside `hptiop_hba` mirrors the driver’s dispatch model: common SCSI logic on top, transport-specific state underneath.
