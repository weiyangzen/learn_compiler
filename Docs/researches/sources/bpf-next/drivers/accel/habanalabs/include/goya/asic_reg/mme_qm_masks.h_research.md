# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_qm_masks.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_qm_masks.h`
Bitfield definitions for the full MME queue manager (`MME_QM`), derived from the `QMAN` prototype. It covers global enable/stop/protection/error fields, producer queue (`PQ_*`) base/size/index/push/status/rate-limiter fields, completion queue (`CQ_*`) config/status/rate-limiter fields, CP message/LDMA/fence/debug fields, and buffer readback registers.

This header depends on `mme_qm_regs.h` for offsets and is broader than `mme_cmdq_masks.h` because it includes producer queue push semantics (`PQ_PUSH0..3`). Integration role is front-end submission plumbing for MME work queues, likely where software posts commands and manages CQ completion flow. Risks: PQ/CQ/CP fields are very repetitive and easy to confuse; several status fields are raw counters without helper abstractions; protection and secure props have security implications. Study note: compared with `MME_CMDQ`, this file looks like the complete queue manager programming model, while CMDQ appears to expose a narrower command-queue-facing subset.
