# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_nport.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_nport.h`
Purpose: exported interface for nport lookup/lifecycle and nport state handlers.

Important symbols/configuration: prototypes for `efc_nport_find/alloc/free/attach`, vport start, and all `__efc_nport_*` states.

Dependencies/integration: included by `efc.h` and used by domain/fabric code.

Risks/study notes: mostly declarative; useful for understanding the nport SM entry points and which states are expected to be externally reachable.
