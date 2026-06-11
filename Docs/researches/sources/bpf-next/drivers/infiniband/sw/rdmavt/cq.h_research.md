# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/cq.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/cq.h`
Purpose: prototypes for the `rdmavt` CQ subsystem.

Important symbols: declarations for create/destroy/notify/resize/poll and global init/exit.

Dependencies/integration: includes `rdma_vt.h` and `rdmavt_cq.h`, so it bridges internal and exported queue types.

Risks/study notes: a small API surface over a relatively stateful implementation.
