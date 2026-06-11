# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_msgq.h

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_msgq.h`
- Purpose: public definitions for the message-queue module: queue sizes, index/free-count helpers, command entry wrapper, queue state, and attach/post/register APIs.
- Important symbols: `BFA_MSGQ_FREE_CNT` and `BFA_MSGQ_INDX_ADD` implement ring arithmetic; `struct bfa_msgq_cmd_entry` carries callback plus message metadata; `struct bfa_msgq_cmdq` and `struct bfa_msgq_rspq` embed FSM state, DMA addresses, mailbox commands, and response-handler tables.
- Dependencies/integration: includes `bfi.h` for the wire ABI and `bfa_ioc.h`/`bfa_cs.h` for IOC notification, DMA, wait counters, and list primitives. `bna_enet.c` uses `bfa_msgq_cmd_set()`, `bfa_msgq_cmd_post()`, and `bfa_msgq_regisr()`.
- Risks/study notes: macros rely on ring depth being a power of two. No explicit locking is exposed here, so users should treat queue operations as serialized by higher-level FSM/interrupt context.
