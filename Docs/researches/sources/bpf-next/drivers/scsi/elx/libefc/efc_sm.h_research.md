# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_sm.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_sm.h`
Purpose: state-machine event enum and framework declarations.

Important symbols/configuration: `enum efc_sm_event` defines the shared event vocabulary for common, domain, nport, login/ELS, node-presence, and backend-session events. `EFC_SM_EVENT_NAME` is the string table initializer.

Dependencies/integration: consumed by every SM-driven module and by trace/log helpers.

Risks/study notes: the event-name initializer does not visibly include entries for every enum member, notably some later events such as `EFC_EVT_GIDPT_DELAY_EXPIRED`, `EFC_EVT_NODE_ACTIVE_IO_LIST_EMPTY`, `EFC_EVT_NODE_SESS_REG_OK`, and `EFC_EVT_NODE_SESS_REG_FAIL`; unresolved entries would yield null strings from `efc_sm_event_name()`. `efc_sm_disable()` is declared here but not defined in the visible subset.
