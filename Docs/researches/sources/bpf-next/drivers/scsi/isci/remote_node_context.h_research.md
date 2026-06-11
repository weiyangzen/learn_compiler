# Research: sources/bpf-next/drivers/scsi/isci/remote_node_context.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/remote_node_context.h`
- Purpose: declares the software RNC object, its states, suspend reasons, callbacks, and public API.
- Important symbols/configuration: `SCIC_SDS_REMOTE_NODE_CONTEXT_INVALID_INDEX` marks unusable RNIs; `enum scis_sds_remote_node_context_states` comes from the `RNC_STATES` macro list; `enum sci_remote_node_context_destination_state` is central for deferred transitions; `SCI_SOFTWARE_SUSPEND_CMD` and `SCI_SOFTWARE_SUSPEND_EXPECTED_EVENT` bind software suspend policy to SCU opcodes/events.
- Dependencies: includes `isci.h` for base types and `struct sci_base_state_machine`; forward-declares request/device types so callers do not need full definitions.
- Integration role: exposes the RNC contract used by remote-device and request logic, especially `is_ready`, `is_suspended`, `resume`, `suspend`, and `is_safe_to_abort`.
- Risks: `sci_remote_node_context_is_being_destroyed()` treats both explicit final-destination and already-initial state as “being destroyed”; callers must understand that this conflates “not yet created” and “destroyed”. Macro-generated enums/string tables require strict ordering consistency with the `.c` implementation.
- Study notes: the header comments describe intended semantics of each `SCI_RNC_*` state and are useful for mapping code paths in the `.c` state table.
