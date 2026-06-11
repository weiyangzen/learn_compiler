# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_driver.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_driver.h`
- Purpose: shared declarations for module-wide services and personality entry points.
- Important symbols: `struct vmci_obj` tags file-private pointers by kind; exported prototypes define the seam between common code and guest/host backends (`vmci_send_datagram`, `vmci_get_context_id`, personality init/exit/activity queries, `vmci_use_ppn64`).
- Dependencies: includes queue-pair and context headers, showing that many subsystems depend on these top-level declarations.
- Integration role: umbrella internal header for cross-file linkage.
- Risks: `vmci_pdev` is global shared device state; many subsystems assume it is valid when guest personality is active.
- Study notes: this header reveals the driver’s split-brain design: common code delegates transport/device specifics to guest/host personality implementations.
