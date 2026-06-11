# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_route.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_route.h`
- Purpose: tiny header for route enum and route function prototype.
- Important symbols: `enum vmci_route { NONE, AS_HOST, AS_GUEST }`.
- Dependencies: only VMCI defs.
- Integration role: shared contract between routing logic and callers in datagram/queue-pair code.
- Risks: none in isolation; semantics live entirely in `vmci_route.c`.
- Study notes: despite its size, this header marks an important architectural seam: policy selection is isolated from transport execution.
