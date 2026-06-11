# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_node.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_node.h`
Purpose: node-level declarations, inline helpers, enums, and prototypes.

Important symbols/configuration: pause flags (`EFC_NODEDB_PAUSE_*`), `MAX_ACC_REJECT_PAYLOAD`, `efc_node_evt_set()`, frame hold/accept helpers, `enum efc_node_enable` plus `efc_node_get_enable()`, and prototypes for lifecycle, dispatch, shutdown, and helper routines.

Dependencies/integration: included from `efc.h`; relies on `struct efc_node` definition in `efclib.h`.

Risks/study notes: this header is the best compact map of node behavior. `efc_node_evt_set()` tracks current/previous state/event strings for debugging, so state naming conventions matter for observability.
