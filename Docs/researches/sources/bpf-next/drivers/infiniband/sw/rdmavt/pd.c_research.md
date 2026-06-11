# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/pd.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/pd.c`
Purpose: generic protection-domain allocation accounting for `rdmavt`.

Important symbols: `rvt_alloc_pd()` and `rvt_dealloc_pd()`. Allocation enforces the device-advertised `max_pd` limit and tags the PD as user or kernel based on `udata`.

Dependencies/integration: uses `struct rvt_dev_info` counters and the `rvt_pd` wrapper from `rdma_vt.h`.

Risks/study notes: intentionally simple; the main state is just the protected allocation counter and `pd->user`.
