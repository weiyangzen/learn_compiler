# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_event.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_event.h`
- Purpose: minimal header exposing event subsystem init/exit and datagram-dispatch entry point.
- Important symbols: just `vmci_event_init`, `vmci_event_exit`, `vmci_event_dispatch`.
- Dependencies: includes `linux/vmw_vmci_api.h`, where event payload types live.
- Integration role: intentionally narrow surface so event consumers do not depend on subscription internals defined in `vmci_event.c`.
- Risks: none beyond ABI expectations from API structs.
- Study notes: the actual subscribe/unsubscribe prototypes are likely from the public VMCI API header rather than this local header.
