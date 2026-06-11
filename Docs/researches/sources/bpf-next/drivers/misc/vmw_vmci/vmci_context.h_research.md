# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_context.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_context.h`
- Purpose: public internal header for VMCI context state, checkpoint/notification ioctl payloads, and context APIs shared across host/guest/datagram/queue-pair code.
- Important symbols: `struct vmci_ctx` aggregates CID, refcount, datagram queue counters, queue-pair/doorbell handle arrays, notifier list, host waitqueue, privilege flags, cred, and notify-page mapping state; checkpoint type enum defines the supported serialized state classes.
- Dependencies: includes `vmci_handle_array.h` and `vmci_datagram.h`; exposes `vmci_deny_interaction()` as the privilege gate reused by datagram, doorbell, and notification code.
- Integration role: this is the shared contract that lets host ioctl code, routing, queue-pair broker, and doorbell/datagram subsystems all talk about a “context” consistently.
- Risks: comments document that `queue_pair_array` is not protected by `context->lock` in all paths, so readers need to respect the queue-pair subsystem’s locking model; several structs are ABI-facing ioctl payloads, so field layout changes are compatibility-sensitive.
- Study notes: the notify mechanism is explicitly host-specific and page-backed; checkpoint enums show which context state the driver considers migratable from this layer.
