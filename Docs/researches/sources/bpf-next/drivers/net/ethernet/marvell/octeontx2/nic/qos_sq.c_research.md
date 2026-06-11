# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos_sq.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos_sq.c`
- Purpose: lifecycle of QoS-specific send queues, SQB aura/pool allocation, SQ enable/disable, and cleanup/flush for QoS leaf queues.
- Important symbols: `otx2_qos_enable_sq()`, `otx2_qos_disable_sq()`, `otx2_qos_sq_aura_pool_init()`, `otx2_qos_sq_free_sqbs()`, `otx2_qos_ctx_disable()`.
- Dependencies: generic queue memory helpers, NPA/NIX mailbox AQ writes, TX cleanup from `otx2_txrx.c`, and hardware register access from `otx2_reg.h`.
- Integration role: operational backend for QoS class changes in `qos.c`; once a class is mapped to a queue, this file provisions and tears down the actual SQ resources.
- Risks: buffer ownership spans aura/pool state, DMA mappings, queue memory, and CQ cleanup. Disabling a QoS SQ while traffic is active depends on explicit flush and NDC sync ordering.
- Study notes: compare its SQ bring-up/teardown with the normal non-QoS queue path in common driver code to understand what is special for QoS queues.
