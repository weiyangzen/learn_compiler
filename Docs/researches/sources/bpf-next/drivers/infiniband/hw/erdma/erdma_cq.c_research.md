# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cq.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cq.c`
This file handles CQ notification, polling, CQE decoding, and CQ cleanup for ERDMA. Important pieces are `erdma_req_notify_cq()`, the opcode/status mapping tables, `erdma_poll_one_cqe()`, and `erdma_remove_cqes_of_qp()` for purging stale completions when resetting/flushing a QP. It integrates CQE hardware layout from `erdma_hw.h` with QP lookup and `ib_wc` reporting; main risks are silently skipping completions for missing QPs, careful owner-bit rewriting during compaction, and protocol-specific UD completion handling for RoCEv2.
