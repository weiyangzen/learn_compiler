# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_datagram.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_datagram.h`
- Purpose: small header for internal datagram queue entries, send/receive ioctl struct, and non-public dispatch APIs.
- Important symbols: `struct vmci_datagram_queue_entry` shadows `dg_size` outside pageable payload memory so queue operations under spinlock can use the size safely; `VMCI_MAX_DELAYED_DG_HOST_QUEUE_SIZE` limits deferred host callback pressure.
- Dependencies: includes `vmci_context.h`, so datagram internals are tightly coupled to context management.
- Integration role: shared by context queuing code and datagram dispatch code; not a full public API header.
- Risks: queue entry size shadowing must stay consistent with `VMCI_DG_SIZE(dg)`; this header reflects internal assumptions about lock-safe queue metadata.
- Study notes: the internal queue entry is the key abstraction for guest-context inbound datagram queues.
