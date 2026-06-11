# Research: sources/bpf-next/include/linux/rio_drv.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/rio_drv.h`
Purpose: driver-facing helper layer on top of the core RapidIO types. It exposes configuration-space accessors, doorbell helpers, mailbox resource initializers, outbound/inbound mailbox APIs, doorbell registration, resource claiming/mapping, port-write hooks, driver registration, and small device-driver data helpers. Integration role is convenience and call-shape normalization: drivers interact with `rio_dev`/`rio_mport` mostly through these wrappers rather than raw ops tables. Risks: many helpers are thin wrappers over transport ops, so error handling and network path assumptions (`rdev->net->hport`, `destid`, `hopcount`) remain the caller’s responsibility.
