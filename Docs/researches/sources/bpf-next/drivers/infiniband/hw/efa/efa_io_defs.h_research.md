# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_io_defs.h

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_io_defs.h`
This file is the EFA data-plane ABI: queue types, opcodes, completion status enums, and the exact TX/RX/CQ descriptor layouts consumed by hardware and userspace-visible queue memory. Important symbols include `struct efa_io_tx_wqe`, `struct efa_io_rx_desc`, `struct efa_io_rx_cdesc[_ex]`, plus mask macros such as `EFA_IO_TX_META_DESC_OP_TYPE_MASK` and `EFA_IO_CDESC_COMMON_Q_TYPE_MASK`. It integrates directly with CQ creation and mmap logic in `efa_verbs.c`; the main risks are ABI sensitivity around struct layout/size, MBZ fields that software must preserve as zero, and the fact that userspace-visible CQ entry sizes are validated against `sizeof()` these structs.
