# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_hw.h

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_hw.h`
This is the ERDMA hardware ABI catalog: PCI BAR layout, register offsets, doorbell formats, queue entry sizes, command opcodes/structs, CQE/RQE/SQE/EQE layouts, and device capability/status encodings. Important symbols include the `ERDMA_CMD_*` masks, request structs like `erdma_cmdq_create_qp_req`, data-plane structs like `erdma_cqe` and `erdma_write_sqe`, and enums for opcodes, queue/event types, and completion status/vendor errors. Nearly every ERDMA source depends on it, so this is the best anchor for binary/ABI study; risk is extremely high sensitivity to exact bit positions and struct layouts.
