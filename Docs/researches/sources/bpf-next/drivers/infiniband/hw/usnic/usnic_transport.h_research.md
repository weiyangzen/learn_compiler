# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_transport.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_transport.h`
Purpose: interface for the transport helper layer. Important symbols: stringifier, socket formatter/address extraction, RoCE port reserve/free, socket ref helpers, init/fini. Dependencies/integration: consumed by QP-group, debugfs, and module init/exit. Risks/study notes: comments clarify lifetime expectations for socket references, which matter because QP flows can pin a userspace socket object.
