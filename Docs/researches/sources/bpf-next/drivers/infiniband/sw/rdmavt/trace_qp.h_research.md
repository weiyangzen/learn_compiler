# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_qp.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_qp.h`
- Purpose: tracepoints for QP hash-table membership and RNR timer actions.
- Important symbols: `rvt_qpinsert`, `rvt_qpremove`, `rvt_rnrnak_add`, `rvt_rnrnak_timeout`, `rvt_rnrnak_stop`.
- Dependencies: QP state fields and `hrtimer` pointer exposure.
- Integration role: useful for observing QP registration/removal and receiver-not-ready backoff transitions in `qp.c`.
- Risks: timer traces report raw `s_flags`; interpretation requires reading QP flag definitions outside this subset.
- Study notes: directly matches the `rvt_add_rnr_timer()` and `rvt_stop_rnr_timer()` paths.
