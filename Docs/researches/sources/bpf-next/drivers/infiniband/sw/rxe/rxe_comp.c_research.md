# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_comp.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_comp.c`
- Purpose: RXE send completer state machine. It consumes response packets, advances WQEs, handles ACK/NAK/RNR/timeout/retry semantics, and posts send completions.
- Important symbols: `enum comp_state`; `retransmit_timer()`; `rxe_comp_queue_pkt()`; `rxe_completer()` main loop; helpers `check_psn()`, `check_ack()`, `do_read()`, `do_atomic()`, `complete_ack()`, `complete_wqe()`, `flush_send_queue()`.
- Dependencies: QP state/task infrastructure, packet decode helpers from `rxe_hdr.h`, CQ posting, DMA copy helpers, timers, and device counters.
- Integration role: core RC requester-side reliability logic for RXE. It complements requester/sender/receiver paths declared in `rxe_loc.h`.
- Risks: highly stateful and concurrency-sensitive. Retry counters, timer-driven retries, RNR backoff, SQ draining notifications, and mixed kernel/user CQE formatting all interact. There is an explicit `TODO` near the RNR timer about destroy-QP protection.
- Study notes: start from `rxe_completer()` and treat the enum as a finite-state-machine map. Cross-check AETH handling with `rxe_hdr.h`.
