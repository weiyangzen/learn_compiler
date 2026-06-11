# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_resource.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_resource.h`
- Purpose: declares resource types, the embedded `struct vmci_resource`, and the registry API.
- Important symbols: `enum vmci_resource_type` separates datagram, doorbell, guest queue-pair, and host queue-pair namespaces; `struct vmci_resource` embeds handle, type, hash node, kref, and completion.
- Dependencies: includes `vmci_context.h`, though the resource layer itself is generic.
- Integration role: shared base struct embedded in subsystem-specific entries.
- Risks: the resource object is not standalone-allocated here; container code must honor the remove/put lifecycle before freeing its enclosing object.
- Study notes: seeing `struct vmci_resource` embedded in datagram/doorbell/queue-pair entries makes ownership flow easier to follow.
