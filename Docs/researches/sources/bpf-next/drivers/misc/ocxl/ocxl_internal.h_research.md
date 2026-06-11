# Research: sources/bpf-next/drivers/misc/ocxl/ocxl_internal.h

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/ocxl_internal.h`
- Purpose: internal OCXL driver ABI between source files; defines core driver structs and internal function prototypes.
- Important symbols: `struct ocxl_fn`, `struct ocxl_afu`, `struct ocxl_context`, `struct ocxl_process_element`, `MAX_IRQ_PER_LINK`, `enum ocxl_context_status`.
- Dependencies: Linux device/cdev/list/PCI types plus public `misc/ocxl.h`.
- Integration role: central schema tying PCI function discovery, AFU registration, file exposure, context state, PASID/ACTAG allocation, and link operations together.
- Risks: `struct ocxl_process_element` layout is hardware ABI; `link.c` enforces size `128` with `BUILD_BUG_ON`, so field changes are dangerous. Several counts/fields (`pasid_count`, `pasid_max`, `actag_enabled`) imply cross-file synchronization obligations.
- Study notes: this header is the best map of subsystem boundaries; unresolved functions here point to the unseen rest of the OCXL implementation.
