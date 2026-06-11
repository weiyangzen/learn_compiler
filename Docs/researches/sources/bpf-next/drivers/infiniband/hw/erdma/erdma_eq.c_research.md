# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_eq.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_eq.c`
This file implements event queues and their interrupt/tasklet handling. Important symbols are `notify_eq()`, `get_next_valid_eqe()`, `erdma_aeq_event_handler()`, CEQ tasklet/IRQ setup, `create_eq_cmd()`, and the multi-CEQ init/uninit paths. Integration-wise it connects MSI-X vectors to firmware-created EQs and then routes AEQ events to CQ/QP event handlers or CQ completions; study the indexing rule carefully because CEQ number 0 in software maps to hardware EQN 1, with EQN 0 reserved for the command queue EQ.
