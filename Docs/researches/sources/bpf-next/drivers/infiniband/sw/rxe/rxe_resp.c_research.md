# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_resp.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_resp.c`
- Purpose: Responder/receive execution state machine for SEND/WRITE/READ/ATOMIC/FLUSH requests, including error classification, completions, acknowledgements, and duplicate replay handling.
- Important symbols: `enum resp_states` drives the large loop in `rxe_receiver()`; `check_psn()`, `check_op_seq()`, `check_resource()`, and `check_rkey()` implement protocol validation; `execute()` applies data movement and invalidation; `read_reply()`, `atomic_reply()`, `atomic_write_reply()`, and `process_flush()` handle RDMA side effects; `do_complete()` posts CQEs.
- Dependencies/config: Uses queue helpers, MR/MW lookup and copy helpers, opcode metadata, responder resource tracking, and network ACK transmit helpers.
- Integration role: This is RXE’s protocol executor for incoming requests and retry replay engine for RC duplicate packets.
- Risks/study notes: Error handling mirrors IB transport classes (A/B/C/D/E/J) in software. Responder resource replay is stateful and tied to PSN ranges. `check_rkey()` contains critical length/padding checks, especially for `ATOMIC_WRITE` and segmented writes.
