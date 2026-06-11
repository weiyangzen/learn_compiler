# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_tx.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_tx.h`
- Purpose: tracepoints for send posting and send completion.
- Important symbols: `rvt_post_one_wr` captures WQE metadata, queue indices, opcode, SSN/PSN, and SGE counts; `rvt_qp_send_completion` traces completion-side dequeue.
- Dependencies: QP/WQE internals and WR opcode symbolic formatting.
- Integration role: mirrors the main send path in `rvt_post_one_wr()` and `rvt_send_complete()`.
- Risks: field interpretation depends on understanding reserved-operation accounting and queue wrap semantics.
- Study notes: the fastest way to correlate posted WRs with completion advancement.
