# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_wqe.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_wqe.h`
- Purpose: defines the on-wire/on-device layout of command, send, and receive WQEs/CQEs plus all related bitfield macros and protocol enums.
- Important symbols: command queue control/header macros (`HINIC_CMDQ_CTRL_*`, `HINIC_CMDQ_WQE_HEADER_*`), SQ task/control macros (`HINIC_SQ_CTRL_*`, `HINIC_SQ_TASK_INFO*_*`), RQ completion parsing macros (`HINIC_RQ_CQE_STATUS_*`, VLAN/RSS helpers), and the descriptor structs `hinic_cmdq_wqe`, `hinic_sq_wqe`, `hinic_rq_wqe`, `hinic_hw_wqe`.
- Dependencies: depends on `hinic_common.h` for shared SGE definitions. This file is the ABI bridge between software packet/command preparation and hardware parsing.
- Integration role: TX/RX paths fill and decode these structures directly, and low-level queue code treats them as opaque payloads. Size helpers like `HINIC_SQ_WQE_SIZE(nr_sges)` and constants like `HINIC_SQ_WQE_MAX_SIZE` drive allocator sizing and shadow-buffer sizing.
- Risks: bitfield programming is entirely macro-based, so bad shifts or mismatched endianness would silently produce malformed descriptors. There are no static assertions for struct sizes/alignment despite hardware-format comments.
- Study notes: pair each macro family with its use site in `hinic_tx.c`, `hinic_rx.c`, and command queue code; this file is mostly meaningful when traced from those callers.
