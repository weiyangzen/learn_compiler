# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_cmds.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_cmds.h`
Purpose: exported prototypes and one shared constant for the mailbox/resource command layer.

Important symbols/configuration: `EFC_SPARAM_DMA_SZ` is the service-parameter DMA size used by both nport and domain allocation flows. Function declarations cover nport/domain/node alloc/attach/free/detach.

Dependencies/integration: used by higher-level state machines and by `efc.h`.

Risks/study notes: this is a narrow API surface, but the small fixed DMA size is significant because callers assume it is sufficient for `READ_SPARM64` payloads.
