# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/ah.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/ah.h`
Purpose: public prototypes for the `rdmavt` AH helpers.

Important symbols: declarations for create/destroy/modify/query AH.

Dependencies/integration: includes `<rdma/rdma_vt.h>` and is consumed by the library and its drivers.

Risks/study notes: minimal surface; behavior lives entirely in `ah.c`.
