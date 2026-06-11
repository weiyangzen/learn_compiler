# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/pinning.h

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/pinning.h`
- Purpose: small public header for the system-pinning path used by user SDMA code.
- Important symbols/config: exports `hfi1_init_system_pinning()`, `hfi1_free_system_pinning()`, and `hfi1_add_pages_to_sdma_packet()`.
- Dependencies/integration: forward-declares queue/request/iovec types so callers do not need full pinning internals.
- Risks: this header exposes only the high-level API; all cache/refcount behavior is hidden in `pin_system.c`, so misuse is mostly about calling order and queue lifetime.
- Study notes: this file marks the pinning subsystem boundary; implementation details such as MMU RB nodes are intentionally private.
