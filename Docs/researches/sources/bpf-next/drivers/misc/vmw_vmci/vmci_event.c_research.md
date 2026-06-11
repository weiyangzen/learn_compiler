# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_event.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_event.c`
- Purpose: implements in-kernel VMCI event subscription, dispatch, and module-lifetime cleanup.
- Important symbols: `struct vmci_subscription`; `subscriber_array[VMCI_EVENT_MAX]` indexed by event; `vmci_event_subscribe/unsubscribe`; `vmci_event_dispatch()` validates payload size/event number then fan-outs through `event_deliver()`.
- Dependencies: uses RCU lists for callback traversal and mutex-protected subscription mutation; relies on VMCI event message types from API headers.
- Integration role: shared event bus for context-removal, context-ID-update, queue-pair peer attach/detach, and any hypervisor-to-host/guest VMCI events surfaced as event datagrams.
- Risks: callbacks run under `rcu_read_lock()` and must not sleep; subscription IDs come from a static incrementing allocator with bounded retry count; `vmci_event_exit()` expects subscribers to be gone already and warns otherwise.
- Study notes: `array_index_nospec()` is used before indexing the subscriber array, so there is explicit speculation-hardening around externally provided event IDs.
