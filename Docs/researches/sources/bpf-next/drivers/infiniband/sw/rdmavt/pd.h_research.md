# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/pd.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/pd.h`
Purpose: prototypes for `rdmavt` PD allocation/deallocation.

Important symbols: `rvt_alloc_pd()` and `rvt_dealloc_pd()` declarations.

Dependencies/integration: included by the transport library and drivers using its PD helpers.

Risks/study notes: no independent behavior; serves as a small public interface for the PD accounting layer.
