# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_req.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_req.c`
- Purpose: Requester/send engine: consume send WQEs, enforce ordering/fencing/credits, fragment into wire opcodes, build packets, send them, and manage retry state.
- Important symbols: `req_retry()` rewinds SQ/WQE DMA state after retry; `next_opcode*()` map WRs to correct wire packet sequence; `init_req_packet()` fills BTH and optional headers; `finish_packet()` copies payload or inline data; `rxe_requester()` is the main send-state machine; `rxe_sender()` pairs requester with completer progress.
- Dependencies/config: Uses opcode tables, queue helpers, AV/AH resolution, MR copy helpers, network transmit routines, and QP timers/state.
- Integration role: This is the active transmit datapath for RC/UC/UD/GSI QPs.
- Risks/study notes: Flow control spans several dimensions: RC ack window (`RXE_MAX_UNACKED_PSNS`), RD atomic credits, SQ drain state, and outstanding SKB throttling. UD oversize behavior intentionally fakes success instead of emitting packets.
