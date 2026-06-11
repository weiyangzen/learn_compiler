# Research: sources/bpf-next/drivers/char/ipmi/ipmi_kcs_sm.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_kcs_sm.c`
Host-side KCS system-interface state machine, closely following the IPMI spec’s write/read/error-abort flow with explicit IBF/OBF timeouts and retry-based recovery before declaring the interface hosed. Important symbols are `enum kcs_states`, the status/control helpers, `start_kcs_transaction()`, `kcs_event()`, and the truncation path that caps incoming replies at `IPMI_MAX_MSG_LENGTH`. Study notes: this is another protocol engine rather than a discoverable device driver; `kcs_debug` controls message/state logging, and error recovery is built around the KCS abort sequence (`KCS_GET_STATUS_ABORT`).
