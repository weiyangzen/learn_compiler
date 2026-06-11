# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_verbs.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_verbs.h`
Purpose: prototypes for usNIC verbs callbacks and helpers. Important symbols: query/create/destroy/modify APIs, mmap, MR registration, and port link-layer query. Dependencies/integration: referenced by `usnic_ib_main.c` when assembling `ib_device_ops`. Risks/study notes: the sparse prototype set mirrors the intentionally limited verbs surface.
