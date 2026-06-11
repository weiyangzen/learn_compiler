# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_msgq.c

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_msgq.c`
- Purpose: host/firmware message-queue transport over DMA rings plus mailbox doorbells. It owns one command queue and one response queue, each driven by a small FSM.
- Important symbols: `cmdq_sm_*` and `rspq_sm_*` gate startup, posting, and doorbell pacing; `__cmd_copy()` writes variable-sized commands into the ring; `bfa_msgq_cmdq_ci_update()` drains pending commands when firmware advances CI; `bfa_msgq_rspq_pi_update()` dispatches responses by `msg_class`; `bfa_msgq_cmdq_copy_req/rsp()` handle firmware copy requests in `BFI_CMD_COPY_SZ` chunks.
- Dependencies/integration: wire format comes from `bfi.h` (`bfi_msgq_*`, `BFI_MC_MSGQ`), public state/layout from `bfa_msgq.h`, and mailbox/IOC lifecycle from `bfa_ioc.h`. `bfa_msgq_notify()` starts/stops the queues on IOC enable/disable/fail events.
- Risks/study notes: queue math assumes power-of-two depths, unknown/absent response handlers stop further response consumption, and callbacks are one-shot and cleared before invocation. Command-copy continuation depends on mailbox queue backpressure behavior.
