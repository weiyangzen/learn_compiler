# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_controlq_api.h

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_controlq_api.h`
- Purpose: public-ish internal API for the IDPF control queue subsystem.
- Important symbols: enums for queue types (`enum idpf_ctlq_type`) and mailbox opcodes (`enum idpf_mbx_opc`), `struct idpf_ctlq_reg`, `struct idpf_ctlq_msg`, `struct idpf_ctlq_create_info`, and `struct idpf_ctlq_info`. Function prototypes expose queue init/add/remove/send/recv/clean/post/deinit.
- Dependencies: includes `idpf_mem.h` for DMA memory types; forward-declares `struct idpf_hw`.
- Integration role: defines the programming model used by the rest of the driver to exchange direct or indirect messages with the control processor over mailbox queues.
- Risks: `struct idpf_ctlq_msg` is a union-heavy transport object where meaning changes by direction and payload mode; misuse can silently corrupt mailbox traffic. Queue type enum includes types not handled by the current `idpf_ctlq_add()` implementation in the visible code.
- Study notes: this header is the best compact reference for how a control-queue message is represented before it is serialized into `struct idpf_ctlq_desc`.
