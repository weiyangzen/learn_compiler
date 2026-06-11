# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/rc.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/rc.c`
- Purpose: RC-specific helpers for AETH credit encoding/decoding and SGE rewind.
- Important symbols: `rvt_compute_aeth()` encodes MSN plus receive credits; `rvt_get_credit()` updates sender-side credit state and may wake the send engine; `rvt_restart_sge()` rewinds an in-flight WQE’s SGE cursor.
- Dependencies: relies on `rvt_get_rq_count()`, queue state from `qp->r_rq`, and send scheduling through `rdi->driver_f.schedule_send`.
- Integration role: complements `qp.c`’s RC retry/timer logic by handling AETH flow control and read retry restart.
- Risks: credit computation intentionally tolerates non-atomic head/tail reads, so credits are approximate under races; correct MSN comparison semantics are essential.
- Study notes: read beside `qp.c` timer/retry code and the AETH tables there.
