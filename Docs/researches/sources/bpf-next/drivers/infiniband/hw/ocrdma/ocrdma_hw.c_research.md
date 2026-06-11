# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_hw.c

Source group: `group-002004-58cb2bb1fde9`
Grouped report: `Docs/researches/groups/group-002004-58cb2bb1fde9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_hw.c`
Purpose: core hardware-control implementation for the Emulex RoCE driver. It owns mailbox command submission/completion, queue allocation and teardown, EQ/CQ/MQ interrupt plumbing, QP/CQ/SRQ/PD/MR lifecycle commands, async event dispatch, DCBX service-level setup, and top-level HW init/cleanup.

Important symbols/configuration:
- Mailbox/error translation: `ocrdma_mbx_cmd`, `ocrdma_nonemb_mbx_cmd`, `ocrdma_get_mbx_errno`, `ocrdma_get_mbx_cqe_errno`.
- Queue/EQ/MQ helpers: `ocrdma_alloc_q`, `ocrdma_free_q`, `ocrdma_build_q_pages`, `ocrdma_ring_*_db`, `ocrdma_create_eqs`, `ocrdma_create_mq`.
- Interrupt path: `ocrdma_irq_handler` walks EQEs, dispatches CQ handlers, rearms EQs, and increments adaptive interrupt counters.
- Resource verbs backends: `ocrdma_mbx_create_cq/qp/srq`, `ocrdma_mbx_destroy_*`, `ocrdma_mbx_alloc_pd/lkey`, `ocrdma_reg_mr`.
- Device discovery/setup: `ocrdma_mbx_query_fw_config`, `ocrdma_mbx_query_dev`, `ocrdma_mbx_query_fw_ver`, `ocrdma_mbx_get_phy_info`, `ocrdma_mbx_get_ctrl_attribs`, `ocrdma_mbx_create_ah_tbl`.
- Flow-control/service-level logic: `ocrdma_mbx_get_dcbx_config`, `ocrdma_parse_dcbxcfg_rsp`, `ocrdma_init_service_level`.
- Adaptive interrupt moderation: `ocrdma_eqd_set_task`, `ocrdma_modify_eqd`.

Dependencies:
- Linux kernel DMA, IRQ, waitqueue, mutex, spinlock, workqueue, endian helpers.
- RDMA core types/events/APIs from `ib_verbs.h`, `ib_cache.h`, `ib_user_verbs.h`.
- Driver-local ABI/layout from `ocrdma.h`, `ocrdma_hw.h`, `ocrdma_verbs.h`, `ocrdma_ah.h`; mailbox constants and wire structs from `ocrdma_sli.h` via `ocrdma_hw.h`.
- NIC-side transport entrypoint `be_roce_mcc_cmd` for some common mailbox commands.

Integration role:
- This is the implementation behind most function declarations in `ocrdma_hw.h`, consumed by `ocrdma_main.c`, verbs code, and stats code.
- It bridges RDMA verbs semantics to firmware mailbox protocol and device doorbells.
- It also mediates async firmware events into RDMA core `ib_event`s and CQ callbacks.

Risks:
- Heavy reliance on exact firmware bitfields and queue sizing; any struct/macro mismatch is ABI-breaking.
- Error handling is uneven: some paths use `BUG()`, some ignore mailbox failures during cleanup, some resource alloc failures can leave partial state.
- Concurrency is subtle around `mqe_ctx`, CQ callbacks, flush lists, and QP state transitions.
- Queue geometry code (`ocrdma_build_q_conf`, CQ count encoding, IRD setup) is hardware-specific and easy to regress.
- `ocrdma_mbx_create_qp` allocates SQ/RQ/IRD DMA buffers across multiple branches; teardown correctness depends on hitting the right labels.

Study notes:
- Read in layers: mailbox transport first, then init path (`ocrdma_init_hw`), then interrupt/event path, then individual resource commands.
- Cross-check every command builder against the matching request/response struct in `ocrdma_sli.h`.
- Pay attention to Gen SKH-R vs older ASIC branches; SRQ, DPP, CQ semantics, and IRD behavior differ.
