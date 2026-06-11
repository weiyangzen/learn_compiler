# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cmdq.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cmdq.c`
This is the ERDMA firmware command transport: SQ/CQ/EQ allocation, doorbell programming, completion wait context management, and synchronous command submission. Important symbols are `erdma_cmdq_init()`, `erdma_post_cmd_wait()`, `push_cmdq_sqe()`, `erdma_poll_single_cmd_completion()`, and the wait-resource pool tracked by `comp_wait_bitmap`, `wait_pool`, and `credits`. It depends on `erdma_hw.h` request/CQE formats plus EQ helpers; a notable risk is that timeout/error paths clear the command queue OK state and do not return the `comp_wait` slot through `put_comp_wait()`, implying the queue is treated as poisoned after serious failures.
