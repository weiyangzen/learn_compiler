# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_qp.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_qp.c`
This file covers ERDMA QP state transitions and the kernel send/recv submission path. Important symbols are iWARP/RoCEv2 modify helpers (`erdma_modify_qp_state_iwarp()`, `erdma_modify_qp_state_rocev2()`), LLP close handling, refcount helpers, SQE/RQE builders (`erdma_push_one_sqe()`, `fill_inline_data()`, `fill_sgl()`), and exported `erdma_post_send()` / `erdma_post_recv()`. It integrates CM state, cmdq state changes, CQ cleanup, and hardware WQE format definitions from `erdma_hw.h`; main risks are opcode-specific layout branching, ring index accounting subtleties, flush/reflush races, and the fact that kernel QP reset/error paths also mutate software queue state and pending CQEs.
